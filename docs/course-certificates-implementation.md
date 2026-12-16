# How LMS course certificates work

* **Discovered:** 2026-11-10, with additions on 2026-11-16 and 2026-12-16
* **Checked against:** openedx-platform `d3a86602dcf`, and `46c8c9b4c8` for the sections marked as such; credentials `5988d6cb`
* **Written by:** Claude; the model version was not recorded for the original sections. Edited for publication, and the 2026-12-16 sections written, by Claude Fable 5.2.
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
* A course with no course modes configured cannot issue certificates, and an honor certificate
  hides signature images by design. Both are easy to trip over. See "Modes" below.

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

### Templates and styling

Checked against `46c8c9b4c8`.

* The default page is `lms/templates/certificates/valid.html`. It inherits
  `accomplishment-base.html` (the HTML shell, body class and stylesheet link) and includes
  partials: `_accomplishment-banner.html`, `_accomplishment-introduction.html`,
  `_accomplishment-rendering.html` (the certificate itself, with signatories and the mode icon),
  `_about-edx.html` and `_about-accomplishments.html`.
* Styling is one compiled stylesheet built from `lms/static/certificates/sass/`.
* The body class is `certificate-<mode>`, where `<mode>` is the raw enrollment mode slug,
  `accomplishment-base.html:47`.
* The mode icon is `/static/certificates/images/ico-<mode>.png`,
  `_accomplishment-rendering.html:19`. Only `ico-honor` and `ico-verified` are shipped, so any
  other mode gets a broken icon.
* Each signature image is rendered as `<img src="${static.url(signature_image_path)}">`,
  `_accomplishment-rendering.html:50-51`. The helper asks the static files storage for a URL and
  falls back to the path as given if that raises, `common/djangoapps/pipeline_mako/templates/static_content.html:32-38`.
  In a rendered page from a production-style deployment the asset path came through unchanged,
  as `/asset-v1:...`.

### Ways to customize the page

Checked against `46c8c9b4c8`. From lightest to heaviest. All of them go through the same view,
so they change what is shown and not who can see it.

1. **Per course, in Studio.** The certificate configuration, and the Advanced Setting
   `cert_html_view_overrides`, which overrides individual context values. Unsafe values are
   dropped, `C/views/webview.py:487-516`.
2. **Per site, in Django admin.** `CertificateHtmlViewConfiguration` is a JSON blob with a
   default section and one section per mode. It supplies wording, logos and links.
3. **A comprehensive theme** can override any of the template files and the stylesheet.
4. **Custom templates in the database.** `CertificateTemplate` holds Mako source, and
   `CertificateTemplateAsset` holds its images and CSS, referenced by slug. Both are edited in
   Django admin, behind `CUSTOM_CERTIFICATE_TEMPLATES_ENABLED`, which is off by default. A custom
   template replaces `valid.html` only: `_render_valid_certificate`, `C/views/webview.py:745-760`,
   renders it with the same context the default template gets. It is the whole document, so it
   brings or links its own CSS and JavaScript.
5. **The `CertificateRenderStarted` filter** runs just before rendering,
   `C/views/webview.py:650-669`. A plugin can change the context, substitute a template, redirect,
   or return a different response.

Custom templates are matched most-specific first, `get_certificate_template`, `C/api.py:465-491`.
Only active templates are considered:

1. organization, mode and course run
2. organization and mode
3. organization only
4. mode only

Within each step a template for the certificate's language beats one with no language.

## Modes

Checked against `46c8c9b4c8`.

* Every mode except `audit` is eligible for a certificate,
  `CourseMode.is_eligible_for_certificate`, `common/djangoapps/course_modes/models.py:818`.
  The setting `DISABLE_HONOR_CERTIFICATES` removes honor as well.
* A course with no `CourseMode` rows is treated as having one mode, audit. So a freshly created
  course cannot issue certificates until a mode is added in Django admin.
* New enrollments go into honor if the course has it, else audit,
  `CourseMode.auto_enroll_mode`, `common/djangoapps/course_modes/models.py:758-774`.
* Studio's Certificates page lists the course's modes without audit,
  `CertificateManager.get_course_modes`, `cms/djangoapps/contentstore/views/certificate_manager.py:224-234`.
  If none remain it shows "This course does not use a mode that offers certificates" and hides
  the editor. The stored configuration is unaffected and still visible in Advanced Settings.
* **An honor certificate hides signature images and the mode icon.** The stylesheet sets
  `display: none` on `.signatory-signature` and `.accomplishment-type-symbol` under
  `.certificate-honor`, with the comment "hide the fancy",
  `lms/static/certificates/sass/_components.scss:487-506`. The image tags are still in the page,
  and signatory names, titles and organizations still show. No other mode has such a rule, and
  there is no setting for it. A theme can override it.
* ID verification is required for generation only when the setting
  `ENABLE_CERTIFICATES_IDV_REQUIREMENT` is on. It defaults to off, `lms/envs/common.py:713-721`,
  and the check does not look at the mode, `C/generation_handler.py:450-454`. So by default a
  verified-mode learner gets a certificate with no ID verification.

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

### Manual revoke and reinstate

Checked against `46c8c9b4c8`.

* **Revoke.** The instructor dashboard's `invalidate_certificate`,
  `lms/djangoapps/instructor/views/api.py:4302-4343`, refuses unless the certificate is currently
  valid and not already invalidated. It creates a `CertificateInvalidation` row holding who did
  it, their notes and an `active` flag, then calls `GeneratedCertificate.invalidate`, which sets
  status `unavailable`.
* **Why it sticks.** The generation code checks for an active invalidation before anything else,
  `_get_cert_status_common` in `C/generation_handler.py`. While one exists, a passing grade cannot bring the
  certificate back. An automatic `notpassing` revocation has no such record, so the next passing
  event regenerates the certificate.
* **Reinstate.** There is no reinstate method. `re_validate_certificate`,
  `lms/djangoapps/instructor/views/api.py:4347-4366`, sets the invalidation inactive and queues
  generation for that learner. The learner must still be eligible, so re-validating someone who
  is no longer passing gives them nothing.
* **Regeneration** reuses the row through `update_or_create` and deliberately keeps
  `verify_uuid`, so the certificate URL is stable across a revoke and reinstate,
  `C/generation.py:57-92`. It overwrites the stored name, grade and mode with current values.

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

## Course export and import

Checked against `46c8c9b4c8`.

* The certificate configuration travels with a course export. It is the settings-scope
  `certificates` field on the course block, and export writes every explicitly set
  settings-scope field of the course block to `policies/<run>/policy.json`,
  `xmodule/modulestore/xml_exporter.py:280-283`. Nothing in export or import treats certificates
  specially, so a configuration arrives as exported, `is_active` included.
* Signature images are course assets and go out with the course's other static files. On import,
  each file under `static/` becomes an asset named after the file, under the target course's key,
  `xmodule/modulestore/xml_importer.py:138-200`.
* `signature_image_path` is a full asset path that includes the course key, such as
  `/asset-v1:Org+Course+Run+type@asset+block@signature.png`. Import does not rewrite it. The
  images resolve only when the course is imported under the same key it was exported from.
* Not in the export: course modes, `CERTIFICATES_HTML_VIEW`, the automatic generation switch,
  `CertificateHtmlViewConfiguration`, and database-stored custom templates.

## Minimum setup to see a certificate issued

Checked against `46c8c9b4c8` by reading code, and partly exercised by hand on a running site:
import of a configuration, the Studio page, preview, and the honor styling.

1. `CERTIFICATES_HTML_VIEW` on for the site. Off by default in the platform.
2. A self-paced course, or `certificates_display_behavior` set to show certificates early.
   An instructor-paced course holds certificates until the end date by default.
3. One graded subsection and a pass mark the learner can reach.
4. An active certificate configuration, in Studio under Settings > Certificates.
5. A `CourseMode` row for the course other than audit, added in the LMS Django admin. `honor`
   needs nothing else and is where new enrollments land.
6. A learner enrolled in that mode who passes.
7. Either the waffle switch `certificates.auto_certificate_generation` on, or the certificate
   requested by the learner or generated by staff from the instructor dashboard.

To revoke and reinstate, use Invalidate Certificates in the instructor dashboard's Certificates
section, then remove the learner from the invalidation table.
