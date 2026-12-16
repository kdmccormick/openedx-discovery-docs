# Open edX discovery docs

Technical discoveries about how Open edX code works, written up while working on the project.
Each doc is a snapshot: its header gives the discovery date and the commits it was checked against.
Verify against current code before relying on a detail.

Most docs were written by an AI agent (Claude) working with @kdmccormick, and each header says so.

## Table of contents

### Assets

* [Asset references in OLX](docs/asset-references-in-olx.md): how media files are referenced from
  component OLX in courses and in libraries, and what the draft `oex-asset:` scheme changes.
  Covers the `/static/` path flattening in course assets.
* [CourseBlock settings that reference static assets](docs/course-settings-asset-references.md):
  the course-level settings (course image, certificate signatures, textbooks and others) that
  point at contentstore assets and are not detected as asset usage. Also explains
  `static_asset_path`.

### Certificates and grades

* [Course and program certificates: documentation map](docs/certificates-documentation-map.md):
  a link-only survey of existing learner, educator, operator and developer docs and ADRs for
  certificates, with the gaps found, including the absence of any author, operator or support
  docs on revoking and reinstating.
* [How LMS course certificates work](docs/course-certificates-implementation.md): data model,
  statuses, Studio configuration, rendering templates and the five ways to customize them, how
  course modes gate issuance and styling, issuance triggers, manual and automatic revocation,
  reinstatement, events, course export and import, and the minimum setup to see one issued.
  Notes what is read live at render time and what is stored.
* [Course passing signals, persisted grades, and program certificates](docs/course-passing-signals-and-grades.md):
  which signals and events fire on grade recalculation, what triggers recalculation, what
  `PersistentCourseGrade` stores, and where a signal-only consumer misses changes.
* [How a passing course grade can become not-passing](docs/how-a-passing-grade-un-passes.md):
  the recompute mechanism, twelve categories of ways a stored pass is lost, which features follow
  the grade and which are sticky, and what the docs say.

### XBlocks

* [How XBlock translations reach the platform](docs/xblock-translations.md): the three OEP-58
  translation paths, why XBlock catalogs are only used by the i18n service, which translator each
  kind of block string uses, and per-block extraction in xblocks-core.
* [Problem block: front-end delivery routes and e2e test coverage](docs/problem-block-frontend-and-e2e-coverage.md):
  the response types that make up a problem, the three routes by which the extracted Problem
  block's JS, CSS and templates reach the browser, and what end-to-end-tests covers and misses.

### Studio

* [Legacy Studio and Legacy Libraries dead-code audit](docs/legacy-studio-dead-code-audit.md):
  an inventory of platform and Authoring MFE code that only served legacy Studio pages, Legacy
  Libraries (V1) authoring or the `_BuiltIn` XBlock classes, and of the preview and edit path
  that must stay. Large: a summary plus seven detailed reports in a subfolder.

### Enterprise

* [`integrated_channels` and `channel_integrations`](docs/integrated-channels-packages.md): the
  two side-by-side copies of enterprise integrated channels, what
  `ENABLE_LEGACY_INTEGRATED_CHANNELS` does and does not select, and how the packages are coupled
  to `enterprise`.
