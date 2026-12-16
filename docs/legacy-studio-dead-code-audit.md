# Legacy Studio and Legacy Libraries dead-code audit

* **Discovered:** 2026-11-12
* **Checked against:** openedx-platform master `d3a86602dc` merged with PR 38985, "remove legacy
  Django unit editor" (a local merge, `2f56e780d2f`); frontend-app-authoring `f2dab4ea`;
  xblocks-core `fbfd878`, for reference only
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by
  Claude Fable 5.2 on 2026-12-16.
* **Method:** seven read-only passes by research agents, one per area, then this summary. Nothing
  was changed, built, or run. Every claim comes from reading code and searching for users.
  "Checked" below means the claim was re-verified after the pass reported it. Everything else is
  as reported by one pass and not re-verified.

An inventory of code in openedx-platform and the Authoring MFE that only served legacy
(Django-rendered) Studio pages, Legacy Content Libraries (V1) authoring, or the `_BuiltIn` XBlock
classes, and of what must stay. It is a snapshot. Removal work has continued since, so check each
item against current code before acting on it.

## Audit criteria

The audit followed two deprecations:

* https://github.com/openedx/openedx-platform/issues/36275, "All Legacy Studio Frontends". Every
  legacy Studio page has been replaced by the MFE or approved for removal without replacement.
* https://github.com/openedx/openedx-platform/issues/37931, "Legacy Content Libraries (V1)". After
  Verawood, all Studio pages for Legacy Libraries go except the migration workflow, and all parts
  of the legacy Randomized Content Block (`library_content`, class `LegacyLibraryContentBlock`) go
  except what is needed to render existing blocks and to migrate them to Problem Banks (V2).

The reports say "dead by decree" for things that these criteria declare dead, whether or not code
still reaches them:

1. Any Django-rendered Studio frontend capability, except what is listed under "must stay".
2. The `_BuiltIn` XBlock classes in openedx-platform, such as `_BuiltInHtmlBlock`, and any code
   reached only from them. Each has a toggle choosing between the built-in and the extracted
   class, and all the toggles are True. The extracted blocks in xblocks-core are supposed to use
   only XBlock and runtime service APIs. An extracted block that depends on platform internals or
   platform static assets is a finding.
3. Legacy Libraries (V1) authoring: creating, viewing, editing and configuring legacy libraries,
   and the authoring side of the legacy Randomized Content Block (its editor, library picker,
   "update now" sync, creating new blocks).

What must stay:

1. Studio's Django rendering of unit-level and block-level previews, which the MFE embeds in
   iframes: the unit embed view (`container_embed_handler`), per-block `student_view`,
   `author_view` and `studio_view` rendering (`xblock_view_handler`), and the block edit view at
   `/xblock/<key>/action/edit` (`xblock_edit_view`), used for blocks with no React editor.
2. Studio's 404 and 500 error pages.
3. For Legacy Libraries, until after the Xylon release: backend storage and rendering of V1
   libraries; learner-side rendering of existing legacy Randomized Content Blocks; the V1 to V2
   migration (UI, Django admin, REST API, `modulestore_migrator`); OLX export of legacy libraries;
   the MFE's legacy libraries listing.
4. JSON and REST APIs that the MFE or other clients use.
5. Anything the LMS uses. Scope is Studio.

Verdicts: `DEAD` (confident, users checked), `PROBABLY DEAD` (strong signs, something unchecked),
`DEAD VIA BUILT-IN BLOCKS` (only reached from `_BuiltIn` classes), `SHARED WITH LMS`, `MUST STAY`,
`NEEDS DECISION`.

## Detailed reports

| File | Area |
| --- | --- |
| [01-routes-views-toggles.md](legacy-studio-dead-code-audit/01-routes-views-toggles.md) | Studio URL routes, Python views, waffle flags, settings |
| [02-templates.md](legacy-studio-dead-code-audit/02-templates.md) | Mako and underscore templates |
| [03-javascript.md](legacy-studio-dead-code-audit/03-javascript.md) | Studio JS, webpack/RequireJS/Karma config |
| [04-sass-assets.md](legacy-studio-dead-code-audit/04-sass-assets.md) | Sass, images, fonts |
| [05-legacy-libraries.md](legacy-studio-dead-code-audit/05-legacy-libraries.md) | Legacy Libraries (V1) and the Randomized Content Block, platform and MFE |
| [06-builtin-xblocks.md](legacy-studio-dead-code-audit/06-builtin-xblocks.md) | `_BuiltIn` XBlocks and what only they reach; xblocks-core cross-check |
| [07-authoring-mfe.md](legacy-studio-dead-code-audit/07-authoring-mfe.md) | Authoring MFE leftovers and the iframe postMessage protocol |

## Headline answers

1. **#36275 (legacy Studio frontends) is nearly done at the page level, with a large tail of dead
   code.** After #38985, three Django-rendered pages outside the kept path remain: course rerun,
   the V1 library page, and git export. Behind them sits a lot of unreachable JS, Sass and
   templates for pages that were removed earlier.
2. **#37931 (Legacy Libraries) post-Verawood removal is mostly not done on the platform**, despite
   the tracking issues being closed. This is the most important finding.

## 1. Legacy Libraries: removal was not completed

See [05-legacy-libraries.md](legacy-studio-dead-code-audit/05-legacy-libraries.md), which has a line-by-line cut for
`library_content_block.py` and a list (A1 to A16) of V1 authoring still reachable over HTTP.

* **The V1 library view/edit page is still served.** Checked: `cms/urls.py:240-244` routes
  `/library/<key>` to `library_handler`, which renders `library.html`
  (`views/library.py:303`). The MFE legacy-library card still passes it as `url`.
* **A V1 library can still be created** with `POST /library/`. Checked: `library_handler` accepts
  POST and calls `_create_library` (`views/library.py:117-129`). The test suite relies on this
  (143 hits), so removal needs a test fixture replacement.
* **The route guard never worked.** Checked: `if toggles.ENABLE_CONTENT_LIBRARIES:` tests a toggle
  object, not its value.
* **New Randomized Content Blocks can still be created.** Checked in part:
  `ADVANCED_COMPONENT_TYPES` is every loaded XBlock minus `COMPONENT_TYPES`
  (`views/component.py:62`), and nothing excludes `library_content`, so a course with
  `library_content` in its advanced modules gets it on the Advanced tab. The pass attributes this
  to #38930 removing `'library'` from `COMPONENT_TYPES`; I did not check that history.
* **None of the block's authoring side was stripped**: library picker, problem-type filter,
  `upgrade_and_sync`, `post_editor_saved` auto-sync, `xmodule/library_tools.py`, and the sync tasks
  in `content_libraries/tasks.py`.
* **Coupling:** the kept listing API reverses the `library_handler` route for each library's `url`
  (`views/course.py:744`, `helpers.py:165`, `widgets/header.html:176`). Remove those together or
  the listing will error.

## 2. Remaining Django-rendered Studio pages

| Page | Route / view | Status |
| --- | --- | --- |
| Course rerun | `course_rerun/<course>` → `course-create-rerun.html` | Dead; MFE has its own page. Checked that it still renders. |
| V1 library | `library/<key>` → `library.html` | Dead by decree; see section 1. Checked. |
| Git export | `export_git/<course>` → `export_git.html` | **Needs decision.** No MFE replacement or link. Checked that it is routed when `EXPORT_GIT` is on. |
| Import, Export | `import.html`, `export.html` | Dead: no Python renders them. Checked. |
| Account activation | `/activate/<key>` → `registration/activation_*.html` | Needs decision. |
| `/not_found`, `/server_error` | `error.html` | Needs decision; separate from the real 404/500 handlers. |
| Dev pages | `dev_mode`, `template/<path>`, `ux/reference/**` | Dev-only; probably removable. |

`base.html` is not on the preview/edit path. Checked: the only kept templates inheriting it are
`404.html` and `500.html`; every other inheritor is in the table above. So `base.html` and its
header, footer and sock widgets can shrink to what an error page needs.

## 3. Dead frontend code behind removed pages

Sizes are as reported by each pass.

* **JS** ([03](legacy-studio-dead-code-audit/03-javascript.md)): about 53 non-spec files (~7,800 lines), roughly 45% of
  non-spec CMS JS, plus ~5,300 lines of specs. Webpack entries `Import`, `CourseOrLibraryListing`
  and `js/factories/library` have only dead consumers (checked: only `import.html` and
  `library.html` reference them; `CourseOrLibraryListing` has none). Five of six r.js modules are
  for removed pages.
* **Underscore templates** ([02](legacy-studio-dead-code-audit/02-templates.md)): 38 of 84 dead (~1,700 lines), plus 11 under
  `video/` dead via the built-in video block, plus 10 mock fixtures (~1,220 lines).
* **Mako templates** ([02](legacy-studio-dead-code-audit/02-templates.md)): about 2,100 lines.
* **Sass** ([04](legacy-studio-dead-code-audit/04-sass-assets.md)): about 6,140 of 18,816 lines in 26 whole files, plus ~1,650
  lines of dead blocks inside kept files (approximate). 28 of 51 CMS images unreferenced on the
  kept path.
* **Python** ([01](legacy-studio-dead-code-audit/01-routes-views-toggles.md)): course-listing helpers in `views/course.py`,
  pass-through wrappers in `views/videos.py` and `views/assets.py`, unreachable halves of
  `get_library_context` and `get_home_context`.
* **Transcript endpoints:** `transcripts/{upload,download,choose,rename}` have no caller in the
  MFE, xblocks-core, or platform JS. Checked: only `check` and `replace` are referenced.

## 4. Toggles and settings

* **The 15 hard-coded `use_new_*` waffle serializer fields can be dropped.** Checked: 15
  `return True` methods in `course_waffle_flags.py`; the MFE's `waffleFlagDefaults` reads none of
  them. Other clients of the endpoint were not checked. Tracked as #37497.
* **`legacy_studio.course_outline`** has no reader. Checked.
* **`legacy_studio.exam_settings`** is still defined and read by a helper. Reported dead.
* **`legacy_studio.pdf_editor`** is a live opt-out to the block's own `studio_view`.
  **Needs decision.**
* Reported dead settings: `GITHUB_PUSH`, `UPLOAD_CHUNK_SIZE_IN_MB`,
  `MAX_ASSET_UPLOAD_FILE_SIZE_URL`, CMS `REQUIRE_JS` (path typo), `ENABLE_LIBRARY_INDEX`,
  `DISABLE_LIBRARY_CREATION`, `SPLIT_LIBRARY_ON_DASHBOARD`, `LIBRARY_BLOCK_TYPES`, a Mako dir
  entry for a directory that does not exist, and a pipeline group listing 12 nonexistent files.

## 5. Authoring MFE

See [07-authoring-mfe.md](legacy-studio-dead-code-audit/07-authoring-mfe.md).

* About 20 links and redirects point at Studio URLs that now only redirect back to the MFE
  (`/course/…`, `/container/…`, `/assets/…`, `/settings/advanced/…`). The platform's redirect-only
  routes cannot be deleted until these are fixed, so the two repos need coordinated changes.
* Routes reported unreachable now that legacy pages are gone: the standalone editor pages,
  `/legacy/preview-changes/:usageKey`, `/component-picker`, `/tagging/components/widget/:contentId`.
  Needs a check that nothing external deep-links to them.
* Dead config: `ENABLE_UNIT_PAGE`, `ENABLE_NEW_VIDEO_UPLOAD_PAGE`, the `isMfePageEnabled`
  parameter. The README still documents nine `legacy_studio.*` flags.
* V1 library leftovers: editor return URLs to the removed page, dead Redux state
  (`librariesV1Enabled` and others), a never-rendered alert.

## 6. Built-in XBlocks (will be removed)

See [06-builtin-xblocks.md](legacy-studio-dead-code-audit/06-builtin-xblocks.md) for the block-by-block removal set in deletion
order.

* Eight pairs: annotatable, discussion, html, lti, poll_question, problem, video, word_cloud.
  Checked: all eight `USE_EXTRACTED_*` settings are `True`.
* Reported size: about 54k lines plus 17 MB of video fixtures. Video ~26k, problem ~19k.
* **Not dead, despite appearances:** boilerplate YAML in `xmodule/templates/{html,problem}/`
  (still read for extracted blocks); shared mixins used by non-extracted blocks; the HTML editor
  JS (used by the LMS bulk-email editor); the XModule metadata editor templates.

### Extracted blocks that still depend on the platform

By the audit criteria each of these is a finding in its own right.

* CSS depends on `common/static/sass/_builtin-block-variables.scss`.
* The problem block requests platform static files by URL (`js/capa/...`, CodeMirror `octave.js`)
  and three platform images.
* Blocks rely on page globals from Studio's vendor bundle (`edx.HtmlUtils`, `Logger`, `gettext`,
  `CodeMirror`, `Backbone`, and others).
* `xblock_video` uses `self.runtime.modulestore` in two places.
* Soft imports of `openedx.core.djangolib.markup` in the poll and discussion blocks (checked;
  inside functions).
* The video block still declares tab templates it never renders.

### Platform hooks that may have silently stopped applying

These would be live bugs, not dead code. Checked that the code is as described; behaviour not
exercised.

* `cms/djangoapps/contentstore/helpers.py:573,598` gates the pointer-node handling on
  `issubclass(xblock_class, XmlMixin)`. Extracted blocks use xblocks-core's own `LegacyXmlMixin`.
* `openedx/core/lib/xblock_serializer/utils.py:219-225` patches `XmlMixin.export_to_file`, which
  extracted blocks do not inherit.
* `@edxnotes` decorates only `_BuiltInHtmlBlock` (`xmodule/html_block.py:373`); xblocks-core has
  no reference to edxnotes.

## 7. The kept preview/edit path, and simplification breadcrumbs

**Kept roots:** `container_embed_handler` (`container_chromeless.html`), `xblock_view_handler`,
`xblock_edit_view` (`container_editor.html`), and 404/500.

**A fourth root, not in the criteria:** `common/templates/xblock_v2/xblock_iframe.html`, the Libraries V2
block embed. Checked: it loads Studio's `cms/js/require-config.js` and hard-codes
`/static/studio/css/studio-main-v1.css` and `course-unit-mfe-iframe-bundle.css`. Those file names
are a URL contract, and any simplification has to keep this template working.

Breadcrumbs, none verified in a browser:

* **Sass:** `course-unit-mfe-iframe-bundle.scss` imports `build-v1` (checked), so iframe pages load
  two full copies of the Studio CSS. One slim entry point is the obvious target. RTL in the embed
  is probably already broken.
* **JS:** `js/factories/base` appears to load twice in the unit iframe. `container_editor.html`
  loads the whole container bundle for side effects and then fetches the modal through RequireJS;
  one small webpack entry could replace both and serve `xblock_iframe.html` too.
* **`container.js`:** about 30 `isIframeEmbed` checks whose other branch is dead, and about 1,500
  lines of subviews bound to DOM the chromeless page does not have. Removing them needs a manual
  run of a split_test unit and a Problem Bank.
* **postMessage protocol:** mapped in [07](legacy-studio-dead-code-audit/07-authoring-mfe.md), about 40 types. Several are
  one-sided (`refreshIframe`, `scrollToXBlock`, `hideXBlockEditorModal`).
* **`xblock_view_handler`:** the paging, `force_render` and placeholder machinery exists only for
  the V1 library page.
* The CMS webpack Karma suite is skipped, so specs for the kept container page and edit modal do
  not run today.

## Known corrections to the detailed reports

* An earlier version of this summary said [05-legacy-libraries.md](legacy-studio-dead-code-audit/05-legacy-libraries.md) was
  wrong about the MFE's `MigrateLegacyLibrariesAlert` never being rendered. The report is right:
  the only caller of `LibrariesList` passes `hideMigationAlert`
  (`src/legacy-libraries-migration/LegacyLibMigrationPage.tsx:196`). Studio Home has no Legacy
  Libraries tab; the legacy listing exists only as the first step of the migration wizard at
  `/libraries-v1/migrate`, reached through "Review Legacy Libraries" on the Libraries tab.
* That button is shown only while some legacy library is unmigrated
  (`WelcomeLibrariesV2Alert.tsx:31`), so once all are migrated there is no UI path to the legacy
  listing or its Export icon.
* [06-builtin-xblocks.md](legacy-studio-dead-code-audit/06-builtin-xblocks.md) says xblocks-core has no real imports of platform
  code. The poll and discussion blocks do import `openedx.core.djangolib.markup` inside functions.

## Known gaps

* Third-party XBlocks that render platform templates or use Studio JS by name were not checked;
  there is no full platform venv in this workspace. `xblock.utils.studio_editable` in the XBlock
  repo does reference `studio_render_children_view.html`, so confirm before touching that file.
* `/api/contentstore/` routes were not matched one by one to MFE callers.
* Django admin was not audited.
* External repos were not searched for callers of legacy routes or of the waffle-flags endpoint.
* Sass line ranges inside kept files are from selector boundaries, not a rule-by-rule check.
