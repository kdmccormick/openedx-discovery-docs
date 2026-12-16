# Course and program certificates: documentation map

* **Discovered:** 2026-10-01, with gaps added on 2026-12-16
* **Checked against:** docs.openedx.org `d69857d440`, openedx-platform `872a112306`, credentials `bc8952fdc2` (not recorded at the time; the commits given are the tips of the default branches on the discovery date)
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.

A link-only survey of existing documentation for **course certificates** and **program
certificates** across the Open edX project. Scope: user-facing docs (learners, course
authors, site operators) and developer/operator docs. For how the code works, see
[How LMS course certificates work](course-certificates-implementation.md).

Hosted docs are linked where they exist; otherwise GitHub source / issues.

---

## 1. User-facing docs (docs.openedx.org)

### Learners

- [Getting a Course Certificate or Badge](https://docs.openedx.org/en/latest/learners/OpenSFD_certificates.html) — viewing, printing, sharing a web certificate; badges section at the end
- [What is the Profile Page](https://docs.openedx.org/en/latest/learners/concepts/open_edx_platform/what_is_profile_page.html) — where certificates/badges surface

### Course authors / educators

- [About Certificates](https://docs.openedx.org/en/latest/educators/concepts/open_edx_platform/about_certificates.html) — concept hub page
- [Manage Course Certificates](https://docs.openedx.org/en/latest/educators/how-tos/set_up_course/manage_certificates.html)
- [Edit Course Certificates](https://docs.openedx.org/en/latest/educators/how-tos/set_up_course/edit_certificate.html)
- [Configure Certificate Availability and Timing](https://docs.openedx.org/en/latest/educators/how-tos/configure_certificate_timing.html)
- [View Certificate Data](https://docs.openedx.org/en/latest/educators/how-tos/data/view_certificate_data.html) · [Certificate Report reference](https://docs.openedx.org/en/latest/educators/references/data/certificate_report.html)
- [What is the Programs Page](https://docs.openedx.org/en/latest/educators/concepts/open_edx_platform/what_is_programs_page.html) — the only educator-facing mention of program certificates
- Badges: [About Badges](https://docs.openedx.org/en/latest/educators/concepts/advanced_features/about_badges.html) · [Manage Course Badges](https://docs.openedx.org/en/latest/educators/how-tos/set_up_course/manage_badges.html)

### Site operators

- [Enabling Course Certificates](https://docs.openedx.org/en/latest/site_ops/install_configure_run_guide/configuration/enable_certificates.html) — `CERTIFICATES_HTML_VIEW`, Studio config, signatories. Explicitly defers program certificates to the credentials repo.
- [Credentials (Badging) — Teak release notes](https://docs.openedx.org/en/latest/community/release_notes/teak/credentials.html) — Credly/Accredible rollout
- [Verifiable Credentials — Palm release notes](https://docs.openedx.org/en/latest/community/release_notes/palm/verifiable_credentials.html)

---

## 2. LMS / edx-platform developer docs

Published under `docs.openedx.org/projects/edx-platform` (app-level `README.rst` and
`docs/` trees are copied into the Sphinx build under `references/docs/...`).

- [`lms/djangoapps/certificates` README](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/README.html) — notes that certificate functionality is scattered across `lms/djangoapps/certificates`, `openedx/core/djangoapps/credentials`, `cms/djangoapps/contentstore/views/certificates.py`, plus static templates in multiple locations
- [`openedx/core/djangoapps/credentials` README](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/openedx/core/djangoapps/credentials/README.html)
- [`openedx/core/djangoapps/programs` README](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/openedx/core/djangoapps/programs/README.html)

### Certificates ADRs

Source: [`lms/djangoapps/certificates/docs/decisions/`](https://github.com/openedx/edx-platform/tree/master/lms/djangoapps/certificates/docs/decisions)

| # | Title | Hosted |
|---|---|---|
| 001 | Allowlist Course Certificate Requirements | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/001-allowlist-cert-requirements.html) |
| 002 | Regular Course Certificate Requirements | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/002-cert-requirements.html) |
| 003 | **Web (HTML) course certificates** | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/003-web-certs.html) |
| 004 | Course certificate Status | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/004-cert-status.html) |
| 005 | Certificate Display Settings | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/005-cert-display-settings.html) |
| 006 | Certificate Date Override | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/006-cert-date-override.html) |
| 007 | Transfer certificate signatures to Credentials IDA | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/007-transfer-certificate-signatures-from-mongo.html) |
| 008 | Leaving PDF Certificate Fields in Certificates Model | [link](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/008-certificate-model-remnants.html) |

### Other

- Programs ADR: [Sync certificate_available_date and visible_date](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/openedx/core/djangoapps/programs/docs/decisions/0001-sync-certificate-available-dates.html)
- Structurizr diagrams (generation + revocation flows): [`certificates/docs/diagrams`](https://github.com/openedx/edx-platform/tree/master/lms/djangoapps/certificates/docs/diagrams) — `.dsl` sources plus rendered PNGs

---

## 3. Credentials service docs

Hosted at [docs.openedx.org/projects/edx-credentials](https://docs.openedx.org/projects/edx-credentials/en/latest/)
(also reachable at `edx-credentials.readthedocs.io`).

- [Overview](https://docs.openedx.org/projects/edx-credentials/en/latest/overview.html) — data model, what the service owns vs. the LMS; states that course certificates "will eventually be migrated to this service"
- [Configuring Certificates](https://docs.openedx.org/projects/edx-credentials/en/latest/configuring_certificates.html) — program certificate configuration, hours of effort
- [Credentials Administration](https://docs.openedx.org/projects/edx-credentials/en/latest/credentials_admin.html) · [Learner Records](https://docs.openedx.org/projects/edx-credentials/en/latest/learner_records.html) · [Pathways](https://docs.openedx.org/projects/edx-credentials/en/latest/pathways.html)
- [Credentials API](https://docs.openedx.org/projects/edx-credentials/en/latest/credentials_api.html) · [Event Bus](https://docs.openedx.org/projects/edx-credentials/en/latest/event_bus.html) · [Program Completion Emails](https://docs.openedx.org/projects/edx-credentials/en/latest/program_completion_emails.html)
- [Theming](https://docs.openedx.org/projects/edx-credentials/en/latest/theming.html) · [Asset Pipeline](https://docs.openedx.org/projects/edx-credentials/en/latest/asset_pipeline.html) — how certificate templates/assets are rendered
- [Credential Sharing](https://docs.openedx.org/projects/edx-credentials/en/latest/sharing/index.html)
  - [Digital Badges](https://docs.openedx.org/projects/edx-credentials/en/latest/sharing/badges/index.html) — Credly, Accredible
  - [Verifiable Credentials](https://docs.openedx.org/projects/edx-credentials/en/latest/sharing/verifiable_credentials/overview.html) — VC 1.1 / OBv3, digital wallets
- [Service-level ADRs](https://docs.openedx.org/projects/edx-credentials/en/latest/decisions.html) — incl. 0007 learner status endpoint, 0008/0009 verifiable credentials

### App-level ADRs *not* in the Sphinx build (GitHub only)

- [Centralize Certificate Available Date](https://github.com/openedx/credentials/blob/master/credentials/apps/credentials/docs/decisions/0001-centralize-certificate-available-date.rst)
- [User Credential Date Override](https://github.com/openedx/credentials/blob/master/credentials/apps/credentials/docs/decisions/0002-user-credential-date-override.rst)
- [Catalog app README](https://github.com/openedx/credentials/blob/master/credentials/apps/catalog/README.rst) · [catalog ADRs](https://github.com/openedx/credentials/tree/master/credentials/apps/catalog/docs/decisions)
- [API ADR: POST as update-or-create](https://github.com/openedx/credentials/blob/master/credentials/apps/api/docs/decisions/0001-post-as-update-or-create.rst)
- [Core ADRs: LMS user ID backfill](https://github.com/openedx/credentials/tree/master/credentials/apps/core/docs/decisions)

---

## 4. Generations of certificates

Based on the docs alone, the lineage looks like **four** generations, not three:

1. **PDF certificates** — generated out-of-process by
   [openedx-unsupported/edx-certificates](https://github.com/openedx-unsupported/edx-certificates)
   via XQueue. Generation removed in Maple
   ([release notes](https://docs.openedx.org/en/latest/community/release_notes/maple.html));
   viewing removed per [DEPR public-engineering#27](https://github.com/openedx/public-engineering/issues/27).
   Model residue documented in
   [ADR 008](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/008-certificate-model-remnants.html).
2. **Web / HTML certificates** — LMS-rendered, Studio-configured; current state for course
   certificates. See
   [ADR 003](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/003-web-certs.html)
   and [Enabling Course Certificates](https://docs.openedx.org/en/latest/site_ops/install_configure_run_guide/configuration/enable_certificates.html).
3. **Credentials-service certificates** — always the system of record for *program*
   certificates; progressively absorbing course-certificate concerns (signatures per
   [ADR 007](https://docs.openedx.org/projects/edx-platform/en/latest/references/docs/lms/djangoapps/certificates/docs/decisions/007-transfer-certificate-signatures-from-mongo.html),
   available-date centralization, learner records). The
   [credentials overview](https://docs.openedx.org/projects/edx-credentials/en/latest/overview.html)
   states course certificates are intended to migrate here.
4. **Badges + Verifiable Credentials** — Credly/Accredible and W3C VC / OBv3 issuance,
   event-bus-driven, inside credentials
   ([sharing docs](https://docs.openedx.org/projects/edx-credentials/en/latest/sharing/index.html)).

---

## 5. Related repos and documentation gaps

### Related

- [frontend-app-learner-record](https://github.com/openedx/frontend-app-learner-record) — MFE rendering program records / VC issuance
- [course-discovery](https://github.com/openedx/course-discovery) — system of record for program *definitions*
- [tutor-credentials](https://github.com/overhangio/tutor-credentials) — operator deployment/config (cited in [Quince release notes](https://docs.openedx.org/en/latest/community/release_notes/quince.html))
- Learning MFE certificate plugin slots:
  [ProgressCertificateStatusSlot](https://github.com/openedx/frontend-app-learning/blob/master/src/plugin-slots/ProgressCertificateStatusSlot/README.md) ·
  [ProgressTabCertificateStatusMainBodySlot](https://github.com/openedx/frontend-app-learning/blob/master/src/plugin-slots/ProgressTabCertificateStatusMainBodySlot/README.md) ·
  [ProgressTabCertificateStatusSidePanelSlot](https://github.com/openedx/frontend-app-learning/blob/master/src/plugin-slots/ProgressTabCertificateStatusSidePanelSlot/README.md)

### Gaps found

- `frontend-app-authoring/src/certificates/` has no README or docs.
- `cms/djangoapps/contentstore` certificate views have no documentation.
- There is no operator-facing documentation for *program* certificates on docs.openedx.org
  at all — the one operator page defers entirely to the credentials repo.
- Credentials app-level ADRs are not wired into the Sphinx toctree (only `docs/decisions/*`
  is globbed), so several ADRs are GitHub-only.

Added 2026-12-16, from a search of the docs.openedx.org source at `a8cd0ea9` for invalidation,
exceptions, regeneration and revocation. No page for course authors, operators or support staff
covers any of these:

- Invalidating a certificate from the instructor dashboard, and re-validating one.
- Certificate exceptions (the allowlist). It appears only in certificates ADR 001 and in the
  Lilac release notes.
- Regenerating a certificate for one learner.
- What happens to a certificate when a learner's grade drops below passing.
- The support tools, including course reset.
- Why a learner's certificate link might stop working.
- That a course needs a non-audit course mode before it can issue certificates, and that an
  honor certificate does not show signature images.

The nearest pages are
[Manage Course Certificates](https://docs.openedx.org/en/latest/educators/how-tos/set_up_course/manage_certificates.html),
which covers create, preview, activate and deactivate, and
[Manage Learner Grades](https://docs.openedx.org/en/latest/educators/how-tos/data/manage_learner_grades.html),
which covers changing grades and does not mention certificates. Revocation is described only for
developers: in certificates ADR 004, in the flow diagrams under
[`certificates/docs/diagrams`](https://github.com/openedx/openedx-platform/tree/master/lms/djangoapps/certificates/docs/diagrams),
and in the `edx.certificate.revoked` entry of the
[student event types reference](https://docs.openedx.org/en/latest/developers/references/internal_data_formats/tracking_logs/student_event_types.html).
