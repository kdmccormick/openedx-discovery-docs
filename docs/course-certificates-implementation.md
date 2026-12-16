# How LMS course certificates work

* **Discovered:** 2026-11-10, with additions on 2026-11-16 and 2026-12-16
* **Checked against:** openedx-platform `d3a86602dcf`, and `46c8c9b4c8` for the last section; credentials `5988d6cb`
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.
* **Method:** read from code by a research agent. Claims marked "spot-checked" were re-verified by hand.

Paths are relative to the openedx-platform root. `C/` means `lms/djangoapps/certificates/`.

See also the [documentation map](certificates-documentation-map.md).

## Headlines

* Almost nothing displayed is snapshotted. Name, course title, signatories, org, template and
  usually the date are read live at render time. Spot-checked.
* Certificate configuration is not in Django admin. It is a modulestore course field edited in
  Studio. Spot-checked.
* No email is sent when a course certificate is issued. Spot-checked for the certificates app.
* Revocation is a large part of the existing system.
* The render view is course-shaped end to end. Templates are reusable. The view is not.

## Data model

`GeneratedCertificate`, `C/models.py:169-559`.

* One mutable row per (user, course run): `unique_together` at line 258, written with
  `update_or_create` in `C/generation.py:77-92`. Regeneration overwrites mode, grade, name.
* Live fields: user, course_id, verify_uuid, grade (string, documented as not the source of
  truth), status, mode, name, created_date, modified_date.
* PDF residue kept on purpose (ADR 008): key, distinction, download_uuid, download_url,
  error_reason.
* `name` is written at issue time but never rendered. The renderer calls
  `get_preferred_certificate_name(user)` live at `C/views/webview.py:316`. So a later name change
  alters an issued certificate immediately.
* Displayed date, `display_date_for_certificate`, `C/api.py:895-929`: a `CertificateDateOverride`,
  else the course's certificate available date, else course end, else `modified_date`, which
  moves on every save. ADR 006 exists because of the resulting drift.
* History: django-simple-history on GeneratedCertificate, CertificateAllowlist,
  CertificateInvalidation, CertificateDateOverride.

## Statuses

Fifteen exist in `C/data.py:43-57`. Current code only sets four (ADR 004):

| Status | Meaning | Set by |
| --- | --- | --- |
| downloadable | Issued and viewable | generation task |
| notpassing | Had a row, now failing | `mark_notpassing`, models.py:339 |
| unavailable | Invalidated manually, by exam rejection, or allowlist removal | `invalidate`, models.py:322 |
| unverified | Would qualify but lacks ID verification | `mark_unverified`, models.py:353 |

## Configuration

* Per-course config is the XBlock field `certificates` on the course block,
  `xmodule/course_block.py:668`. Shape: a list of configs with id, name, description, is_active,
  version, optional course_title, and signatories of name, title, organization,
  signature_image_path. Signature images are course assets.
* Edited through Studio endpoints in `cms/djangoapps/contentstore/views/certificates.py` and
  `certificate_manager.py`.
* Activation gates viewing only, not issuance. Generation requires only
  `CERTIFICATES_HTML_VIEW` and `course_overview.cert_html_view_enabled`, `C/utils.py:86-92`.
  A downloadable row can exist with no active config and renders the "invalid" page.
  Spot-checked.
* Preview: `?preview=<mode>` builds an unsaved certificate object for course staff.
* Only the first config and the first organisation are ever used.
* No versioning of signatories. `version: 1` is a schema constant.
* Editing a signatory or title changes every issued certificate on next load. Deleting or
  deactivating the config makes every issued certificate render the "invalid" page.
* No server-side limit on signatory count was found.
* There is no configured issuing organisation. It is derived live from the course's org.
* Django-side pieces: `CertificateTemplate` and `CertificateTemplateAsset` (optional custom Mako
  templates stored in the DB, off by default), `CertificateHtmlViewConfiguration` (site-wide JSON context),
  `CertificateGenerationCourseSetting`, and the waffle switch
  `certificates.auto_certificate_generation`.
* Both `CERTIFICATES_HTML_VIEW` and the auto-generation switch default to off.

## Rendering

`C/views/webview.py`. `certificates/<uuid>` goes to `render_cert_by_uuid` (447-458), which
requires status downloadable, else HTTP 404. Public, no login. Then `render_html_view`
(519-673): loads the course from modulestore, the CourseOverview, checks viewability dates,
finds the active config, optionally calls Discovery, picks a template, builds context, runs the
`CertificateRenderStarted` filter, and renders `certificates/valid.html` or a DB template.

From the stored row it uses only verify_uuid, mode, and modified_date as a date fallback.
Everything else is live.

Coupling is deep: course key, modulestore block, CourseOverview, course modes, the
course-to-org link, per-course settings, Discovery. There is no seam for a non-course credential.

## Issuance

Single funnel: `generation_handler.generate_certificate_task`, which checks eligibility
synchronously and queues the Celery task `tasks.generate_certificate` with a two second delay.
The task declares retries but never calls retry.

Triggers: `COURSE_GRADE_NOW_PASSED` (`openedx/core/djangoapps/signals/signals.py:30`, fired from
`lms/djangoapps/grades/course_grade_factory.py:192`), allowlist save, ID verification approved,
enrollment track change, the learner's self-generation button, instructor batch, support tool,
management commands, and re-validation after an invalidation is lifted.

Eligibility: not CCX, not a beta tester, passing grade, no active invalidation, an enrollment
exists (need not be active), mode eligible for a certificate, ID verification if required, not
already downloadable, HTML certificates enabled. Not checked: an active config, or the
certificate available date. Those only gate visibility.

## Revocation

All paths end in `_revoke_certificate`, `C/models.py:366-453`. The row is never deleted.

| Path | Result |
| --- | --- |
| `COURSE_GRADE_NOW_FAILED`, unless allowlisted | notpassing |
| Instructor invalidation, creates `CertificateInvalidation` | unavailable |
| Proctored exam rejected, creates no invalidation row | unavailable |
| Removed from allowlist | unavailable |
| Unenrollment, refund, mode downgrade, name change | no change |

Afterwards the certificate URL is a 404. There is no "revoked" page. Credentials is told
"revoked", and program certificates are re-evaluated on `COURSE_CERT_REVOKED`,
`openedx/core/djangoapps/programs/signals.py:93-116`.

## Events and email

* Every save emits Django `COURSE_CERT_CHANGED` and openedx-event `CERTIFICATE_CHANGED`.
* Every save with a passing status emits `COURSE_CERT_AWARDED` and `CERTIFICATE_CREATED`, so
  "created" fires on every save, not only the first.
* Revocation emits `COURSE_CERT_REVOKED` and `CERTIFICATE_REVOKED`.
* Only created and revoked go to the event bus, behind a setting.
* Event payloads carry `CourseData`.
* No email. No receiver in openedx-platform sends one.

## Other surprises

* The app README says "Status: Maintenance" and that functionality is scattered.
* Certificates ADR 007, accepted, plans to move signatures and config to the Credentials
  service. No implementation was found.
* Heavy PDF-era residue in fields, statuses, models and URLs.
* `C/models.py` imports enrollment, instructor task, milestones and name-affirmation code at
  module level.

## How many course certificate implementations exist

Added 2026-11-16. One live implementation: LMS web certificates, described above. PDF
certificates are dead, with residue left in the LMS code. The Credentials service has a
`CourseCertificate` model and receives awarded and revoked statuses pushed from the LMS, for
learner records and program completion, but it does not issue or render course certificates.
Its certificate view rejects anything that is not a `ProgramCertificate`,
`credentials/apps/credentials/views.py:101` at credentials `5988d6cb`. Badges and verifiable
credentials in Credentials were not examined.

## Revoke, reinstate and export

Read against openedx-platform `46c8c9b4c8`.

* Manual revoke: the instructor dashboard creates a `CertificateInvalidation` (who, notes, `active`) and calls
  `GeneratedCertificate.invalidate`, status `unavailable`. The generation code checks for an active invalidation
  first, which is what stops a passing grade from bringing the certificate back.
* Reinstate: `re_validate_certificate` sets the invalidation inactive and queues generation. There is no separate
  reinstate path. The learner must still be eligible.
* Regeneration reuses the row via `update_or_create` and keeps `verify_uuid`, so the URL is stable. It overwrites
  the stored name, grade and mode.
* Export: the certificate configuration is the settings-scope `certificates` field on the course block, so it is
  written to `policies/<run>/policy.json` with every other course setting. Import has no certificate-specific
  handling, so it arrives as exported, active flag included.
* Signature images are course assets. On import each file in `static/` becomes an asset named after its file,
  under the target course's key. The configuration's `signature_image_path` is a full asset path including the
  course key and is not rewritten, so images only resolve when the target course key matches.
* Course modes, the `CERTIFICATES_HTML_VIEW` flag and the `certificates.auto_certificate_generation` switch are
  outside the export.
* Docs gap, checked against docs.openedx.org source of 2026-10-22: nothing for authors, operators or support on
  invalidating, re-validating, exceptions (allowlist), regenerating, or what a grade drop does to a certificate.
