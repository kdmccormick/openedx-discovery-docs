# Audit pass 03: Studio (CMS) JavaScript and its build/test configuration

Repo: `openedx-platform`, master plus PR 38985 (`2f56e780d2f`).
All paths below are relative to that repo unless they start with `xblocks-core/` or `frontend-app-authoring/`.
Nothing was modified, built or run. Line counts are from `wc -l`.

## Summary

* **About 53 non-spec files (~7,800 lines) under `cms/static/js` are unreachable from every kept
  page** and can be deleted outright: the course outline, Studio home, course rerun, files/assets,
  import/export, legacy library page, course updates/handouts, plus a set of orphan models and
  views. That is roughly 45% of the non-spec CMS JS (17,900 lines).
* **Ten spec files (~5,300 lines), 37 underscore templates (~1,700 lines) and 10 mock templates
  (~1,200 lines) go with them.** `spec/views/pages/container_spec.js` is partly dead (its paged
  container half).
* **Four of the eight Studio webpack entries are removable or reducible**: `Import`,
  `CourseOrLibraryListing` and `js/factories/library` have only dead consumers
  (`CourseOrLibraryListing` has none at all). `js/sock` is needed only by `base.html`, which the
  404/500 pages still inherit.
* **Five of the six r.js optimizer modules in `cms/static/cms/js/build.js` are for removed pages**
  (`asset_index`, `course_create_rerun`, `export`, `index`, `outline`). Only `js/factories/base`
  is still requested.
* **There is a third kept root that the task description did not name**:
  `common/templates/xblock_v2/xblock_iframe.html` (Libraries V2 block embed, rendered by
  `openedx/core/djangoapps/xblock/rest_api/views.py:164`). For `studio_view` it loads
  `cms/js/require-config.js` and `js/views/xblock_editor.js` straight from Studio's static files
  through RequireJS. That keeps the metadata editor and RequireJS config alive independently of
  the unit iframe.
* **The CMS video transcript/translation editor JS (6 files, ~1,740 lines, plus 6 specs, ~1,800
  lines, plus 11 templates) is dead via built-in blocks**: only `_BuiltInVideoBlock` emits the
  markup that triggers it. It is statically imported by `js/views/metadata.js`, so that file
  needs a small edit.
* **Inside the kept unit iframe, about 1,500 lines of statically imported JS never do anything**
  (`container_subviews.js`, the page-title and access field editors, the move modal, two library
  modals), because `container_chromeless.html` has none of the DOM they attach to and iframe mode
  posts a message to the MFE instead. Removing them needs edits to `views/pages/container.js`.
* **Both CMS webpack and CMS Karma suites are already rotting**: `main_webpack.js` imports a spec
  that does not exist, both Karma configs reference a missing `jasmine.cms.conf.js`, and
  `package.json` skips the cms-webpack suite. `webpack-config/file-lists.js` lists six CMS files
  that no longer exist.
* **Extracted blocks still lean on page globals and platform static files** (`edx.HtmlUtils`,
  `Logger`, `gettext`, `CodeMirror`, `$.cookie`, `STATIC_URL/js/capa/...`,
  `js/vendor/CodeMirror/octave.js`). That is another pass's territory but it pins part of
  `base_vendor` and some vendor files.

## Findings

### How the kept roots were established

Kept views and the templates they render (searched `render_to_response|render_to_string` in
`cms/`):

| View | Template | JS it loads |
| --- | --- | --- |
| `container_embed_handler` (`cms/djangoapps/contentstore/views/component.py:196`) | `cms/templates/container_chromeless.html` (standalone, does not inherit `base.html`) | pipeline group `base_vendor`; webpack `commons`, `js/factories/context_course`, `js/factories/container`; `cms/js/require-config.js`; RequireJS `require(['js/factories/base'])`; underscore templates in `CONTAINER_TEMPLATES` (`component.py:68`) plus `common/templates/image-modal.underscore` |
| `xblock_edit_view` (`cms/djangoapps/contentstore/views/block.py:397`) | `cms/templates/container_editor.html` (standalone) | `base_vendor`; webpack `commons`, `js/factories/container` (loaded for side effects, `ContainerFactory` is never called); `cms/js/require-config.js`; RequireJS `require(['js/models/xblock_info', 'js/views/modals/edit_xblock'])` |
| `xblock_view_handler` (`block.py`) and `_studio_wrap_xblock` (`cms/djangoapps/contentstore/views/preview.py:384-386`) | `cms/templates/studio_xblock_wrapper.html`, `component.html`, `html_error.html` | webpack `js/factories/xblock_validation` (added to the fragment in Python at `preview.py:384`, called at `studio_xblock_wrapper.html:43`), webpack `js/factories/tag_count` (`studio_xblock_wrapper.html:52`) |
| `render_404` / `render_500` / `not_found` / `server_error` (`cms/djangoapps/contentstore/views/error.py`) | `404.html`, `500.html`, `error.html`, all inheriting `cms/templates/base.html` | `base_vendor`; webpack `commons`, `js/sock` (if authenticated), `js/factories/context_course` (only if `context_course`); `cms/js/require-config.js`; RequireJS `js/factories/base` |
| `embed_block_view` (`openedx/core/djangoapps/xblock/rest_api/views.py:164`) | `common/templates/xblock_v2/xblock_iframe.html` | For `studio_view`: `{{cms_root_url}}/static/studio/cms/js/require-config.js` (line 49) and RequireJS `js/views/xblock_editor.js` (line 306), for xmodule types `MetadataOnlyEditingDescriptor` and `SequenceDescriptor` |
| XBlock fragments | `cms/lib/xblock/authoring_mixin.py:45`, `cms/lib/xblock/tagging/tagging.py:69` | `js/xblock/authoring.js`, `js/xblock_asides/structured_tags.js` as plain script URLs |

The reachability graph was built with a small script that parses `define([...])`, `require([...])`,
`import` and `require('...')` and resolves module names the way `webpack.common.config.js`
(`resolve.modules`, `resolve.alias`) and `cms/static/cms/js/require-config.js` (`paths`) do.
Roots: `js/factories/container`, `js/factories/context_course`, `js/factories/tag_count`,
`js/factories/xblock_validation`, `js/factories/base`, `js/models/xblock_info`,
`js/views/modals/edit_xblock`, `js/sock`, `cms/js/require-config`. Dynamic requires in the kept
set were checked: the only one is `loadJavaScript` in
`common/static/common/js/components/utils/view_utils.js:291`, which loads XBlock resource URLs.
Every file in the dead set was then cross-checked by grepping its module id and basename across
the repo (templates, Python, JS, webpack and Karma config), excluding specs and other dead files.

### DEAD: unreachable CMS JS source (53 files, ~7,775 lines)

Verdict for everything in this section: **DEAD**. No kept template, webpack entry or kept module
imports these. Referrers found are listed; they are all dead themselves.

**Course outline (12 files, ~3,400 lines).** Only referrer was `js/factories/outline`, which is
referenced only by `cms/static/cms/js/build.js:25`. No template requires it.

* `cms/static/js/factories/outline.js` (16)
* `cms/static/js/views/pages/course_outline.js` (313)
* `cms/static/js/views/course_outline.js` (570)
* `cms/static/js/views/xblock_outline.js` (364)
* `cms/static/js/views/modals/course_outline_modals.js` (1,503)
* `cms/static/js/models/xblock_outline_info.js` (14)
* `cms/static/js/utils/drag_and_drop.js` (394)
* `cms/static/js/utils/copy_to_clipboard.js` (32)
* `cms/static/js/views/course_highlights_enable.js` (55)
* `cms/static/js/views/course_video_sharing_enable.js` (67)
* `cms/static/js/views/course_manage_tags.js` (54)
* `cms/static/js/views/utils/create_course_utils.js` (38), shared with home and rerun below

**Studio home (6 files, ~545 lines).** `js/factories/index` is referenced only by `build.js:24`.
`CourseOrLibraryListing` is referenced only by its own webpack entry
(`webpack.common.config.js:102`); no template calls `renderReact` or `static:webpack` for it in
`cms/` (searched `CourseOrLibraryListing` repo-wide).

* `cms/static/js/factories/index.js` (42)
* `cms/static/js/index.js` (211)
* `cms/static/js/utils/cancel_on_escape.js` (17)
* `cms/static/js/views/utils/create_library_utils.js` (37)
* `cms/static/js/views/utils/create_utils_base.js` (122)
* `cms/static/js/features_jsx/studio/CourseOrLibraryListing.jsx` (95), and with it the whole
  `cms/static/js/features_jsx/` directory

**Course rerun page (2 files, ~100 lines).** Referrer is `cms/templates/course-create-rerun.html:19`,
rendered by `course_rerun_handler` (`cms/djangoapps/contentstore/views/course.py:374`, routed at
`cms/urls.py:127`). The MFE has `frontend-app-authoring/src/course-rerun`, so the Django page is
dead by decree 1. The view and template belong to another pass; they must go together with:

* `cms/static/js/factories/course_create_rerun.js` (5)
* `cms/static/js/views/course_rerun.js` (93)

**Files/assets page (5 files, ~550 lines).** `js/factories/asset_index` is referenced only by
`build.js:20`.

* `cms/static/js/factories/asset_index.js` (20)
* `cms/static/js/collections/asset.js` (49)
* `cms/static/js/models/asset.js` (24)
* `cms/static/js/views/asset.js` (97)
* `cms/static/js/views/assets.js` (363)

**Import and export pages (4 files, ~950 lines).** `cms/templates/import.html` and
`cms/templates/export.html` are the only referrers and neither is rendered anywhere (searched
`'import.html'`, `"import.html"`, `'export.html'`, `"export.html"` in `cms`, `common`, `openedx`).

* `cms/static/js/features/import/factories/import.js` (166)
* `cms/static/js/features/import/views/import.js` (340), and with them the whole
  `cms/static/js/features/` directory
* `cms/static/js/factories/export.js` (58)
* `cms/static/js/views/export.js` (390)

**Legacy library page (6 files, ~650 lines).** Referrer is `cms/templates/library.html:30`,
rendered by `library_handler` (`cms/djangoapps/contentstore/views/library.py:303`, routed at
`cms/urls.py:243`). Dead by decree 3 (viewing/editing legacy libraries). Template and view belong
to another pass.

* `cms/static/js/factories/library.js` (30)
* `cms/static/js/views/pages/paged_container.js` (54)
* `cms/static/js/views/paged_container.js` (278)
* `cms/static/js/views/library_container.js` (6)
* `cms/static/js/views/paging.js` (145)
* `cms/static/js/views/paging_header.js` (134)

**Course updates and handouts (5 files, ~500 lines).** No referrers outside this group.

* `cms/static/js/views/course_info_update.js` (335)
* `cms/static/js/views/course_info_handout.js` (106)
* `cms/static/js/views/course_info_helper.js` (33)
* `cms/static/js/models/course_update.js` (17)
* `cms/static/js/models/module_info.js` (13)

**Orphans, already unreferenced by any non-spec code (13 files, ~1,150 lines).**

* `cms/static/js/collections/group.js` (112) and `cms/static/js/models/group.js` (49): group
  configurations leftovers
* `cms/static/js/models/assignment_grade.js` (15)
* `cms/static/js/models/checklist.js` (5)
* `cms/static/js/models/location.js` (58)
* `cms/static/js/models/section.js` (38): only `spec/models/section_spec.js`
* `cms/static/js/models/settings/course_grader.js` (75): only
  `spec/models/settings_course_grader_spec.js`; removes the `models/settings/` directory
* `cms/static/js/models/validation_helpers.js` (19)
* `cms/static/js/views/list.js` (120), `list_item.js` (92), `list_item_editor.js` (80)
* `cms/static/js/views/manage_users_and_roles.js` (315)
* `cms/static/js/views/validation.js` (177)

### DEAD: specs and spec fixtures for the above

Verdict **DEAD** for each file listed. Subject is in the dead set.

| Spec | Lines | Dead subject |
| --- | --- | --- |
| `cms/static/js/spec/views/pages/course_outline_spec.js` | 2,578 | course outline |
| `cms/static/js/spec/views/paged_container_spec.js` | 520 | `views/paged_container.js`, `paging_header.js` |
| `cms/static/js/spec/views/assets_spec.js` | 494 | assets |
| `cms/static/js/spec/views/assets_squire_spec.js` | 433 | assets |
| `cms/static/js/spec/views/paging_spec.js` | 382 | `views/paging.js` |
| `cms/static/js/spec/utils/drag_and_drop_spec.js` | 380 | `utils/drag_and_drop.js` |
| `cms/static/js/spec/views/pages/course_rerun_spec.js` | 210 | `views/course_rerun.js` |
| `cms/static/js/spec/views/pages/index_spec.js` | 166 | `js/index.js` |
| `cms/static/js/spec/models/section_spec.js` | 71 | `models/section.js` |
| `cms/static/js/spec/models/settings_course_grader_spec.js` | 62 | `models/settings/course_grader.js` |

Total 10 files, 5,296 lines.

* `cms/static/js/spec/views/pages/container_spec.js` (877 lines): **partly DEAD**. It imports
  `js/views/pages/paged_container` and tests library paging alongside the unit page. The paged
  half and its use of `mock-container-paged-xblock` and `mock-xblock-paged` go; the rest stays.
* `cms/static/js/spec_helpers/assertion_helpers.js` (88) and
  `cms/static/js/spec_helpers/validation_helpers.js` (34): **DEAD**. Searched
  `assertion_helpers` and `validation_helpers` repo-wide; no spec imports either (the only hits
  are `models/validation_helpers.js`, itself dead, and a self reference).
* Dead mock templates in `cms/templates/js/mock/` (10 files, 1,222 lines), each used only by a
  dead spec or by nothing: `mock-course-outline-page`, `mock-course-rerun-notification`,
  `mock-create-course-rerun`, `mock-index-page`, `mock-outline`, `mock-container-paged-xblock`,
  `mock-xblock-paged` (these two are used only by the paged half of `pages/container_spec.js`),
  and `mock-paged-container-xblock`, `mock-settings-page`, `mock-unit-page` (no users at all
  today).
* Spec runner lists that must be trimmed with them: `cms/static/cms/js/spec/main.js:255-281`,
  `cms/static/cms/js/spec/main_squire.js` (`assets_squire_spec` entry),
  `cms/static/cms/js/spec/main_webpack.js` (`course_outline_spec` import).

### DEAD: underscore templates used only by dead JS (37 files, 1,696 lines)

`cms/static/templates` is a symlink to `cms/templates/js`, so these fall in this area. Each name
was grepped as `'name'`, `"name"`, `name.underscore` and `name-tpl`; the only referrers are the
dead files named.

* Only `views/modals/course_outline_modals.js`: `access-editor`, `content-visibility-editor`,
  `course-outline-modal`, `discussion-editor`, `due-date-editor`,
  `embed-link-share-link-editor`, `full-page-share-link-editor`, `grading-editor`,
  `highlights-editor`, `highlights-enable-editor`, `publish-editor`, `release-date-editor`,
  `self-paced-due-date-editor`, `settings-modal-tabs`, `show-correctness-editor`,
  `staff-lock-editor`, `subsection-share-link-modal-tabs`, `summary-configuration-editor`,
  `timed-examination-preference-editor`, `unit-access-editor`
* Only outline views: `course-outline` (526 lines), `xblock-outline`,
  `course-highlights-enable`, `course-manage-tags`, `course-video-sharing-enable`
* Only assets views: `asset-library`, `asset`
* Only course updates views: `course_info_handouts`, `course_info_update`
* Only `views/list.js`: `list`. Only `views/paging_header.js`: `paging-header`. Only
  `views/manage_users_and_roles.js`: `team-member`
* No referrer at all: `asset-upload-modal`, `edit-chapter`, `section-name-edit`,
  `transcript-organization-credentials`, `verification-access-editor`

Also **DEAD**: `cms/templates/js/copy-clipboard-button.underscore`. It is listed in
`CONTAINER_TEMPLATES` (`cms/djangoapps/contentstore/views/component.py:74`) so it is inlined into
both kept pages, but no JS calls `loadTemplate('copy-clipboard-button')` (searched
`copy-clipboard-button` in `cms/static/js`). Remove it from the list too.

### DEAD: webpack entry points (`webpack.common.config.js:100-107`)

| Entry | Verdict | Evidence |
| --- | --- | --- |
| `Import` | DEAD | only `cms/templates/import.html:191`, never rendered |
| `CourseOrLibraryListing` | DEAD | no consumer anywhere |
| `js/factories/library` | DEAD | only `cms/templates/library.html:30` (legacy library page) |
| `js/sock` | MUST STAY for now | `cms/templates/base.html:183`; see "Needs a decision" on error pages |
| `js/factories/container` | MUST STAY | `container_chromeless.html`, `container_editor.html` |
| `js/factories/context_course` | MUST STAY | `container_chromeless.html`, `base.html:165` |
| `js/factories/xblock_validation` | MUST STAY | `preview.py:384`, `studio_xblock_wrapper.html:43` |
| `js/factories/tag_count` | MUST STAY | `studio_xblock_wrapper.html:52` |

Other dead configuration in the webpack files:

* `webpack-config/file-lists.js`, `textBangUnderscore`: six CMS entries point at files that no
  longer exist (`cms/static/js/certificates/views/certificate_details.js`,
  `certificate_editor.js`, `certificate_preview.js`, `signatory_details.js`,
  `signatory_editor.js`, and `cms/static/js/views/experiment_group_edit.js`). **DEAD** today.
  After the deletions above, `cms/static/js/views/assets.js` and
  `cms/static/js/views/paging_header.js` (in `textBangUnderscore`) and
  `cms/static/js/views/paging.js` (in `namespacedRequire`) also go. Still needed:
  `views/license.js`, `views/modals/move_xblock_modal.js`, `views/move_xblock_breadcrumb.js`,
  `views/move_xblock_list.js` and the `common/.../feedback*.js`, `view_utils.js` entries.
  The same list has four missing non-CMS files (`progress_circle_view.js` and three
  `learner_profile` views): SHARED WITH LMS, out of scope, noted only.
* `webpack.common.config.js` `resolve.alias['backbone.associations']`: **DEAD** once
  `models/group.js` goes (its only non-spec user).
* `webpack.common.config.js` `resolve.modules`: `common/static/coffee/src` and
  `common/static/xmodule` do not exist on disk. **DEAD** entries (shared file, harmless).
* `webpack.dev.config.js` and `webpack.prod.config.js` have nothing CMS-specific. The
  `requireCompatConfig` second build in `webpack.prod.config.js` exists only so RequireJS can
  load webpack bundles by unhashed name; no CMS template does that. SHARED WITH LMS; not checked
  on the LMS side.

### DEAD: RequireJS optimizer and RequireJS config entries

`cms/static/cms/js/build.js` is still the live r.js profile (`REQUIRE_BUILD_PROFILE` in
`openedx/envs/common.py:2381`, `OptimizedFilesMixin` in `openedx/core/storage.py:47`). The file
itself **MUST STAY** while RequireJS does, but:

* `modules` entries `js/factories/asset_index`, `js/factories/course_create_rerun`,
  `js/factories/export`, `js/factories/index`, `js/factories/outline` (`build.js:20-25`):
  **DEAD**. Only `js/factories/base` is requested by a kept template.
* `paths.xmodule: 'empty:'` and the `shim.xmodule` block (`build.js:62, 91-99`): **DEAD**. The
  RequireJS module `xmodule` maps to the URL `/xmodule` (`require-config.js:147`), which has no
  route in `cms/urls.py`, and no RequireJS-loaded module depends on `xmodule` (only the webpack
  factories import it, where it resolves to `cms/djangoapps/pipeline_js/js/xmodule.js`).
* `paths.youtube: 'empty:'` (`build.js:63`): DEAD VIA BUILT-IN BLOCKS, see below.

`cms/static/cms/js/require-config.js` **MUST STAY** (loaded by all three iframe pages and
`base.html`), but these entries have no remaining user:

| Entry | Verdict | Evidence |
| --- | --- | --- |
| `paths['xmodule']` (line 147) | DEAD | as above |
| `paths['backbone-relational']` (136) | DEAD | no module requires it; searched `backbone-relational` |
| `paths['backbone.associations']` (137) and its shim | DEAD | only dead `models/group.js` |
| `paths['backbone.paginator']` (138) and its shim | DEAD in CMS | only dead `views/paged_container.js` |
| `paths['jquery.markitup']` (115) and its shim | DEAD in CMS | no CMS module requires it |
| `paths['jquery.fileupload*']`, `['jquery.iframe-transport']` (124-127) and shims | DEAD in CMS | only dead `asset_index.js`, `assets.js`, `import.js` |
| `paths['moment']`, `['moment-timezone']` (132-133) | DEAD in CMS | only dead `import.js`, `export.js`; `xblock_iframe.html` defines its own `moment` |
| `paths['jquery.scrollTo']`, `['jquery.flot']`, `['jquery.qtip']` | PROBABLY DEAD in CMS RequireJS | only `pipeline_js/js/xmodule.js` uses them, and that is reached through webpack, not RequireJS. Unchecked: third-party XBlocks calling `require(['jquery.qtip'])` in Studio |
| `paths['draggabilly']`, `['hls']`, `['youtube']`, shim `youtube` | DEAD VIA BUILT-IN BLOCKS | used by `xmodule/assets/video/public/js/*` (built-in video); dead `utils/drag_and_drop.js` was the only CMS user of `draggabilly` |
| `paths['jquery.ajaxQueue']` (117) and shim | DEAD VIA BUILT-IN BLOCKS | only `views/video/transcripts/utils.js` |
| shim entries `video.dev`, `vjs.youtube`, `rangeslider`, `annotator`, `annotator-harvardx`, `share-annotator`, `richText-annotator`, `reply-annotator`, `tags-annotator`, `diacritic-annotator`, `flagging-annotator`, `grouping-annotator`, `ova`, `osda` (lines 292-338) | DEAD | none has a `paths` entry and `common/static/js/vendor/ova` does not exist |
| shim `cms/js/main: {deps: ['js/src/ajax_prefix']}` and `js/src/logger` | MUST STAY | `factories/base` |
| `REQUIRE_JS = "js/vendor/requiresjs/require.js"` (`cms/envs/common.py:640`) | PROBABLY DEAD | the path does not exist (`requiresjs` typo). Unchecked: whether `openedx-django-require` reads it when `REQUIRE_STANDALONE_MODULES` is empty |

### DEAD VIA BUILT-IN BLOCKS: video transcript and translation editors in CMS JS

The Studio-side video settings UI is triggered only by markup from
`cms/templates/widgets/video/transcripts.html` and by metadata field types `VideoList` and
`VideoTranslations`, which only `xmodule/video_block/video_block.py:593, 845` emits. That class is
`_BuiltInVideoBlock`. The extracted block's `studio_view` returns a bare
`<div data-metadata=...>` with no `metadata_edit` class (`xblocks-core/src/xblock_video/block.py:253`),
so `XBlockEditorView` never builds an editor for it.

| File | Lines |
| --- | --- |
| `cms/static/js/views/video/transcripts/editor.js` (required only by `cms/templates/widgets/video/transcripts.html:35`) | 246 |
| `cms/static/js/views/video/transcripts/metadata_videolist.js` | 404 |
| `cms/static/js/views/video/transcripts/utils.js` | 335 |
| `cms/static/js/views/video/transcripts/message_manager.js` | 231 |
| `cms/static/js/views/video/transcripts/file_uploader.js` | 211 |
| `cms/static/js/views/video/translations_editor.js` | 315 |

Total 6 files, 1,742 lines. With them:

* Specs: all of `cms/static/js/spec/video/` (6 files, 1,806 lines).
* Templates: all of `cms/templates/js/video/` (11 files, 232 lines).
* Vendor: `common/static/js/vendor/jquery.ajaxQueue.js` (only user is `transcripts/utils.js`).
* `common/static/js/src/youtube_fallback.js` (only referrer is `require-config.js:162`).

What has to change with it: `cms/static/js/views/metadata.js:5-13, 101-102` imports
`VideoList`, `VideoTranslations` and `TranscriptUtils` statically, so those imports and the two
`Metadata.*` assignments must be removed in the same change. `Metadata.FileUploader` (line 581,
the video handout field) is also built-in-video-only (`video_block.py:627`); if it goes,
`cms/static/js/views/uploads.js`, `cms/static/js/models/uploads.js`,
`cms/templates/js/upload-dialog.underscore`, `metadata-file-uploader-entry.underscore` and
`metadata-file-uploader-item.underscore` lose their last user (verdict for those: PROBABLY DEAD
VIA BUILT-IN BLOCKS; unchecked: third-party XModule-style blocks emitting `FileUploader`).

### PROBABLY DEAD: kept-path imports that never run inside the iframes

These files are statically imported by `cms/static/js/views/pages/container.js`, so the graph
keeps them, but in the only page that still instantiates `ContainerPage`
(`container_chromeless.html`, always `isIframeEmbed: true`) they do nothing. Deleting them needs
edits to `pages/container.js`. Verdict **PROBABLY DEAD**; unchecked item for all of them: a
manual run of the unit page, including a split_test unit and a Problem Bank.

| File | Lines | Why it is inert |
| --- | --- | --- |
| `cms/static/js/views/pages/container_subviews.js` | 601 | `MessageView`, `ContainerAccess`, `Publisher`, `PublishHistory`, `ViewLiveButtonController`, `TagList` are bound to `.container-message`, `.container-access`, `#publish-unit`, `#publish-history`, `.nav-actions`, `.unit-tags` (`container.js:86-128`). Those selectors exist only in dead `library.html` and dead outline templates (grepped each across the repo). |
| `cms/static/js/views/xblock_string_field_editor.js` | 129 | bound to `.wrapper-xblock-field` (`container.js:72`), which exists only in `library.html` and outline templates |
| `cms/static/js/views/xblock_access_editor.js` | 26 | same selector (`container.js:78`) |
| `cms/static/js/views/modals/move_xblock_modal.js`, `views/move_xblock_list.js`, `views/move_xblock_breadcrumb.js` | 443 | `showMoveXBlockModal` constructs the modal, then in iframe mode posts `showMoveXBlockModal` to the MFE and returns before `modal.show()` (`container.js:886-930`) |
| `cms/static/js/views/modals/preview_v2_library_changes.js` | 117 | iframe mode posts `showXBlockLibraryChangesPreview` and returns (`container.js:609-632`) |
| `cms/static/js/views/utils/move_xblock_utils.js` | 131 | used only by the move modal and `container_subviews.js`; it is the last user of `common/static/common/js/components/views/feedback_alert.js` |
| `cms/static/js/views/components/add_library_content.js` | 76 | `AddXBlockComponent` is only created for split_test pages in iframe mode (`container.js:315`); unchecked whether its library picker branch (`add_xblock.js:103-117`) can still be reached there |

Templates that are inlined into the page for these and nothing else (251 lines):
`publish-xblock`, `publish-history`, `container-message`, `container-access`, `tag-list`,
`xblock-string-field-editor`, `xblock-access-editor` (all in `CONTAINER_TEMPLATES`), and the
`text!` imports `move-xblock-modal`, `move-xblock-list`, `move-xblock-breadcrumb`.

Specs that go with them if removed: `spec/views/pages/container_subviews_spec.js` (624),
`spec/views/xblock_string_field_editor_spec.js` (165), `spec/views/move_xblock_spec.js` (795),
`spec/views/modals/move_xblock_modal_spec.js` (86).

Also in this class: the non-iframe branches all through `pages/container.js` (the file tests
`this.options.isIframeEmbed` about 40 times). Every `else` path is unreachable because
`container_chromeless.html` hard-codes `isIframeEmbed: true` and `canEdit: true`. Likewise the
`isLibraryPage` / `isLibraryContentPage` branches once `library.html` is gone.

### Vendor libraries and `common/static` JS

Method: each file under `common/static/js/vendor`, `common/static/js/src` and
`common/static/common/js` was grepped by name across the repo (excluding the vendor directory
itself, `node_modules`, locale files and docs).

**CMS-only and dead**

| File | Verdict | Evidence |
| --- | --- | --- |
| `common/static/js/vendor/backbone-associations-min.js` | DEAD | users: dead `cms/static/js/models/group.js`, CMS spec config, `require-config.js`, webpack alias |
| `common/static/js/vendor/backbone-relational.js`, `backbone-relational.min.js` | DEAD | only `require-config.js:136` and one spec config; no module requires it |
| `common/static/js/vendor/jquery.ajaxQueue.js` | DEAD VIA BUILT-IN BLOCKS | only `views/video/transcripts/utils.js` |
| `common/static/js/src/youtube_fallback.js` | DEAD VIA BUILT-IN BLOCKS | only `require-config.js:162` |

**CMS-only and on the kept path (MUST STAY)**

`common/static/js/vendor/domReady.js`, `jquery.form.js` (see breadcrumbs: only `uploads.js`
really uses it), `jquery.smooth-scroll.min.js`, `html5-input-polyfills/number-polyfill.js`,
`requirejs/text.js`, and `common/static/common/js/components/views/feedback_alert.js` (only via
`move_xblock_utils.js`, see above).

**SHARED WITH LMS (out of scope, recorded because CMS config names them)**

`jQuery-File-Upload/` (26 files; every CMS user is dead, LMS users are
`lms/static/js/views/image_field.js` and the instructor dashboard), `markitup/` (LMS course
wiki), `CodeMirror/` and `codemirror-compressed.js` (LMS wiki, instructor dashboard;
`xblocks-core/src/xblock_problem/capa/inputtypes.py:949` loads
`STATIC_URL/js/vendor/CodeMirror/octave.js`), `tinymce/`, `flot/`, `jquery.qtip.min.js`,
`timepicker/`, `date.js`, `jquery-ui.min.js`, `jquery.leanModal.js`, `jquery.cookie.js`,
`URI.min.js`, `url.min.js`, `draggabilly.js`, and in `common/static/js/src`:
`accessibility_tools.js`, `ajax_prefix.js`, `ie_shim.js`, `jquery_extend_patch.js`,
`jquery.immediateDescendents.js`, `lang_edx.js`, `logger.js`, `tooltip_manager.js`,
`utility.js`, `gettext_fallback.js`. Also `common/static/common/js/components/views/list.js`,
`paginated_view.js`, `paging_footer.js`, `paging_header.js`, `search_field.js`, `tabbed_view.js`
(LMS teams, bookmarks, edxnotes; their CMS users `views/assets.js` and `views/paged_container.js`
are dead).

**No user anywhere (not Studio-specific, PROBABLY DEAD, noted for whoever owns `common/static`)**

`common/static/js/vendor/jquery.inlineedit.js`, `jquery.tablednd.js`,
`mersenne-twister-min.js`, and `common/static/js/src/CSS3_workarounds.js`: grepping
`inlineedit`, `tablednd|tableDnD`, `mersenne`, `CSS3_workarounds` finds nothing outside the files
themselves. Unchecked: use from course content or themes.

**`scripts/copy-node-modules.sh`**: of the 13 files it copies into
`common/static/common/js/vendor`, the kept CMS path uses `jquery.js`, `jquery-migrate.js`,
`underscore.js`, `underscore.string.js`, `backbone.js`, `require.js` (all in `base_vendor`,
`cms/envs/common.py:603-624`) and `jquery.scrollTo.js` (bundled through
`pipeline_js/js/xmodule.js`). `backbone.paginator.js`, `moment-with-locales.js`,
`moment-timezone-with-data.js` lose their CMS users but the LMS still uses them. `hls.js` is
built-in-video only on the CMS side. Nothing in that script becomes removable from the CMS
change alone.

### Karma and Jasmine configuration

* `cms/static/karma_cms.conf.js:46` and `cms/static/karma_cms_webpack.conf.js:41` reference
  `jasmine.cms.conf.js`, which does not exist anywhere in the repo. **DEAD** line.
* `cms/static/karma_cms.conf.js:31` has spec pattern `js/certificates/spec/**/*spec.js`; that
  directory does not exist. **DEAD** line.
* `cms/static/cms/js/spec/main_webpack.js:19` imports `js/spec/views/module_edit_spec.js`, which
  does not exist, so the cms-webpack suite cannot build. `package.json:18` already skips it
  ("Skipped broken lms-webpack and cms-webpack tests", issue 35956). The eight other specs it
  lists (`container_spec`, `edit_xblock_spec`, `move_xblock_spec`, `pages/container_spec`,
  `pages/container_subviews_spec`, `xblock_editor_spec`, `xblock_string_field_editor_spec`,
  `factories/xblock_validation_spec`, `cms.runtime.v1_spec`) are therefore not running today.
  **NEEDS DECISION** (see below).
* `cms/static/cms/js/spec/main.js` references `js/spec/test_utils`, which does not exist
  (stale path or shim entry). **DEAD** line.
* `cms/static/karma_cms_squire.conf.js` and `main_squire.js` run three specs:
  `assets_squire_spec` (dead), `video/translations_editor_spec` and
  `video/file_uploader_editor_spec` (both dead via built-in blocks). Once those go the squire
  suite is empty, so `karma_cms_squire.conf.js`, `main_squire.js`, the `test-cms-require` script
  (`package.json:25`) and the `squire` alias become **DEAD**.
* `cms/static/xmodule_js` (symlink to `xmodule/js`) is used only by the Karma runners
  (`main.js`, `main_squire.js` paths, `common/static/common/js/karma.common.conf.js`); it is in
  `STATICFILES_IGNORE_PATTERNS` (`openedx/envs/common.py:2353`). MUST STAY while CMS Karma does.

### What CMS JS loads from the XBlock side (`xmodule/`), for the built-in blocks pass

* `webpack.common.config.js:133-134`: entries `XModuleShim` (`xmodule/js/src/xmodule.js`) and
  `VerticalStudentView`. Added to fragments by `xmodule/x_module.py:205` and
  `xmodule/vertical_block.py:168`.
* `cms/static/js/factories/container.js:6` and `library.js:7` import `xmodule`, which webpack
  resolves to `cms/djangoapps/pipeline_js/js/xmodule.js` (first entry in `resolve.modules`). It
  pulls `codemirror`, `tinymce`, `jquery.tinymce`, `jquery.qtip`, `jquery.scrollTo`,
  `jquery.flot`, `jquery.cookie`, `utility` into the container bundle and publishes
  `window.CodeMirror`, `window.RequireJS`, MathJax config and the MathJax CDN script. Its
  `requireQueue([])` call loads nothing. `cms/djangoapps/pipeline_js/` has no Python views or
  templates left (`cms/envs/common.py:300` still adds a `pipeline_js/templates` directory that
  does not exist).
* `cms/static/js/views/xblock_editor.js` builds the metadata editor from a
  `.metadata_edit[data-metadata]` element. That markup comes from
  `cms/templates/widgets/metadata-edit.html`, used by blocks that are **not** being removed:
  `ItemBankBlock` (`xmodule/item_bank_block.py:59`), `ConditionalBlock`
  (`conditional_block.py:139`), `SplitTestBlock` (`split_test_block.py:154`, via
  `metadata-only-edit.html`), `LegacyLibraryContentBlock`, and the `raw-edit.html` family
  (`editing_block.py:28`, custom tag). So `js/views/metadata.js` and the `metadata-*`
  templates stay regardless of the `_BuiltIn` removal.
* RequireJS calls from built-in editor templates: `cms/templates/widgets/source-edit.html:33`
  (`jquery.leanModal`, `codemirror/stex`), `widgets/video/codemirror-edit.html:8` (`codemirror`),
  `widgets/video/transcripts.html:31` (`js/views/video/transcripts/editor`). The last two are
  video-only.
* Page globals the extracted blocks in `xblocks-core` rely on (grepped `src/`, excluding vendor,
  specs and tests): `edx.HtmlUtils` (discussion, problem, video), `gettext` (five blocks),
  `Logger` (problem, video), `$.cookie` (video), `CodeMirror` (annotatable, problem), `MathJax`
  (discussion, html, problem), `Backbone` and `URI` (discussion), `window.CMS` (problem, video),
  `analytics` (video). Platform static files requested by URL from
  `xblocks-core/src/xblock_problem/capa/inputtypes.py`: `js/capa/src/jschannel.js`,
  `js/capa/src/jsinput.js`, `js/vendor/CodeMirror/octave.js`, `js/capa/schematicinput.js`,
  `js/capa/chemical_equation_preview.js`, `js/capa/src/formula_equation_preview.js`,
  `js/capa/design-protein-2d.js`, `js/capa/edit-a-gene.js`. Per the brief this is a finding for
  the extracted-blocks pass: the block depends on platform static assets.

## Must stay

Reached from the kept templates. Counts are non-spec lines.

* **Entry points**: `cms/static/js/factories/container.js`, `context_course.js`, `tag_count.js`,
  `xblock_validation.js`, `base.js`; `cms/static/js/sock.js` (error pages only, via `base.html`).
* **Page plumbing**: `cms/static/cms/js/main.js` (CSRF header, `$.postJSON`, global ajax error
  notification and `studioAjaxError` postMessage), `cms/static/cms/js/require-config.js`,
  `cms/static/cms/js/build.js`, `cms/static/cms/js/xblock/cms.runtime.v1.js`,
  `cms/static/js/base.js`, `cms/djangoapps/pipeline_js/js/xmodule.js`.
* **Unit iframe**: `cms/static/js/views/pages/container.js` (1,344), `views/pages/base_page.js`,
  `views/container.js`, `views/xblock.js`, `views/baseview.js`, `views/utils/xblock_utils.js`,
  `views/utils/tagging_drawer_utils.js`, `views/components/add_xblock.js`,
  `add_xblock_button.js`, `add_xblock_menu.js` (split_test units only),
  `views/modals/select_v2_library_content.js` (Problem Bank picker), `views/modals/base_modal.js`,
  `views/tag_count.js`, `views/xblock_validation.js`, and models `xblock_info.js`,
  `xblock_container_info.js`, `custom_sync_xblock_info.js`, `component_template.js`,
  `course.js`, `tag_count.js`, `xblock_validation.js`, collection `component_template.js`,
  utils `module.js`, `templates.js`, `modal.js`, `handle_iframe_binding.js`, `date_utils.js`,
  `change_on_enter.js`.
* **Block edit iframe (`/xblock/<key>/action/edit`) and the V2 library embed**:
  `views/modals/edit_xblock.js`, `views/xblock_editor.js`, `views/metadata.js`,
  `views/abstract_editor.js`, `views/license.js`, `models/metadata.js`, `models/license.js`,
  `collections/metadata.js` (the `License` field type is emitted generically at
  `xmodule/x_module.py:696`).
* **Underscore templates**: `basic-modal`, `modal-button`, `edit-xblock-modal`,
  `editor-mode-button`, `edit-title-button`, `edit-upstream-alert`, `add-xblock-component`,
  `add-xblock-component-button`, `add-xblock-component-menu`,
  `add-xblock-component-menu-problem`, `add-xblock-component-support-legend`,
  `add-xblock-component-support-level`, `xblock-validation-messages`, `tag-count`,
  `license-selector`, `metadata-editor`, `metadata-number-entry`, `metadata-string-entry`,
  `metadata-option-entry`, `metadata-option-public-access`, `metadata-list-entry`,
  `metadata-dict-entry`, and `common/static/common/templates/image-modal.underscore`,
  `common/static/common/templates/components/system-feedback.underscore`.
* **`common/static` on the kept path**: `common/js/components/utils/view_utils.js`,
  `common/js/components/views/feedback.js`, `feedback_notification.js`, `feedback_prompt.js`,
  `common/js/xblock/core.js`, `common/js/xblock/runtime.v1.js`, and the vendor files listed
  under "CMS-only and on the kept path" plus the shared ones.
* **`base_vendor` pipeline group** (`cms/envs/common.py:603-632`): all three iframe pages and
  `base.html` load it; extracted blocks depend on its globals.
* **Specs for kept code**: `cms/static/cms/js/spec/main_spec.js`,
  `spec/xblock/cms.runtime.v1_spec.js`, and in `cms/static/js/spec`:
  `factories/xblock_validation_spec`, `models/{component_template,course,license,metadata,upload,xblock_info,xblock_validation}_spec`,
  `utils/{handle_iframe_binding,module}_spec`,
  `views/{baseview,container,license,metadata_edit,upload,xblock,xblock_editor,xblock_validation}_spec`,
  `views/modals/{base_modal,edit_xblock}_spec`, `views/pages/container_spec` (unit half), and
  `spec_helpers/edit_helpers.js`, `modal_helpers.js`.

## Needs a decision

1. **404/500 pages and `base.html`.** `404.html`, `500.html` and `error.html` inherit
   `cms/templates/base.html`, which is the only reason `js/sock.js`, the `js/sock` webpack entry,
   the r.js `js/factories/base` bundle, `widgets/header.html`, `widgets/sock.html` and
   `widgets/footer.html` survive. The error pages use none of that behaviour beyond the user
   dropdown. Decide whether the error pages get a minimal standalone template. If yes,
   `base.html`, `js/sock.js` and the last RequireJS-optimized module can go once the other
   `base.html` children are settled (`export_git.html`, `dev/dev_mode.html`,
   `registration/activation_*.html` rendered from `common/djangoapps/student/views/management.py:751-762`,
   `ux/reference/*`, `fragments/standalone-page-bootstrap.html` from
   `openedx/core/djangoapps/plugin_api/views.py:135`). None of those loads page-specific JS.
2. **`export_git` page** (`cms/djangoapps/contentstore/views/export_git.py:52`, routed at
   `cms/urls.py:248` behind `EXPORT_GIT`). Django-rendered, no MFE equivalent found in
   `frontend-app-authoring/src`. It has no JS of its own; it only matters here because it keeps
   `base.html` alive.
3. **Legacy visibility editor**: `cms/static/js/xblock/authoring.js` (62 lines), loaded by
   `cms/lib/xblock/authoring_mixin.py:45` for `visibility_view`, served through
   `xblock_view_handler` (`block.py:242`). In the unit iframe the "Manage Access" click posts
   `manageXBlockAccess` to the MFE and returns (`pages/container.js:509-530`), and
   `frontend-app-authoring/src` never requests `visibility_view`. So nothing first-party opens it
   any more. It is still a reachable `xblock_view_handler` view name, which the brief says must
   stay as a class. Leaning PROBABLY DEAD together with `cms/templates/visibility_editor.html`
   and `mock-xblock-visibility-editor.underscore`.
4. **`StructuredTagsAside`**: `cms/static/js/xblock_asides/structured_tags.js` (48 lines), loaded
   by `cms/lib/xblock/tagging/tagging.py:69`, registered at `pyproject.toml:471`. It decorates
   `author_view`, so it renders inside the kept unit iframe when the aside is enabled through
   `XBlockAsidesConfig`. It predates `openedx_tagging`. Not settled by the brief.
5. **CMS Karma suites.** The webpack suite is broken and skipped, so the specs for the kept
   container page, edit modal and CMS runtime do not run. Either repair it for the kept subset or
   delete `karma_cms_webpack.conf.js`, `main_webpack.js` and those specs as untested weight.
6. **`Metadata.FileUploader` and the upload dialog** (see the video section). Whether to treat
   the `FileUploader` metadata field type as a de facto API for third-party blocks.
7. **RequireJS as a de facto API for third-party XBlocks in Studio.** The `paths` and `shim`
   entries in `require-config.js` are visible to any XBlock JS that calls the global `require`.
   The dead entries listed above have no first-party user, but removing aliases such as
   `jquery.qtip`, `jquery.fileupload` or `moment` could break a third-party block that relied on
   them. Decide how conservative to be.

## Breadcrumbs

### Simplifying the kept preview/edit path

* **`js/factories/base` is evaluated twice in the unit iframe.** `container_chromeless.html`
  calls `require(['js/factories/base'])` through RequireJS and then loads the webpack
  `js/factories/container` bundle, which itself does `import './base'` and `import 'cms/js/main'`
  (`factories/container.js:7-8`). So `js/base.js` and `cms/js/main.js` run once as RequireJS
  modules and once inside the bundle. `main()` registers `$(document).ajaxError` each time, which
  would mean two error notifications and two `studioAjaxError` messages per failure. Not verified
  in a browser. Dropping the RequireJS call from the template looks safe and would also remove
  the last consumer of the r.js-optimized `js/factories/base` from this page.
* **`container_editor.html` mixes both loaders.** It loads the whole container bundle only for
  side effects (CSRF setup, runtime registration) and never calls `ContainerFactory`, then pulls
  `js/models/xblock_info` and `js/views/modals/edit_xblock` through RequireJS. Those two are not
  in `build.js` `modules`, so in production each dependency is a separate unbundled request
  (roughly 25 files). A small webpack entry, for example `js/factories/edit_xblock`, exporting a
  function that builds `XBlockInfo` and opens `EditXBlockModal`, would replace both.
* **`xblock_iframe.html` has the same problem** for `studio_view`: it injects Studio's
  `require-config.js` and fetches `js/views/xblock_editor.js` and its whole dependency tree
  unoptimized. It could use the same small webpack entry.
* **One small bundle for the unit embed looks feasible.** What the embed actually needs:
  `XBlockView` plus fragment resource loading (`views/xblock.js`, `view_utils.loadJavaScript`),
  `cms.runtime.v1`, the click handlers in `pages/container.js` that post messages to the MFE,
  `ContainerView` drag reordering (`views/container.js`, needs jQuery UI sortable), the
  validation and tag-count widgets, and the add-component widget for split_test. It does not
  need `container_subviews.js`, the string-field and access editors, the move and library-sync
  modals, `EditXBlockModal`, or the metadata editor (the edit modal lives in the other iframe).
* **`js/factories/base` pulls far more than the iframes use.** Its dependency list
  (`factories/base.js:3-4`) is `js/base`, `cms/js/main`, `js/src/logger`, `datepair`,
  `accessibility`, `ieshim`, `tooltip_manager`, `lang_edx`, `js/models/course`,
  `jquery_extend_patch`. In `js/base.js` most of the `domReady` body targets header chrome that
  the chromeless pages do not render (`.js-header-user-menu`, `.nav-dd` course nav, `.wrapper-sock`
  smooth scroll, `a[rel="modal"]` leanModal, `.action-notification-close`). What the iframes use
  from it: the body click handler that closes `.nav-dd` action menus and posts
  `toggleCourseXBlockDropdown`, and `IframeUtils.iframeBinding()`. `jquery.form` and
  `jquery.leanModal` are imported by `base.js` without a kept caller of `.ajaxForm` on these
  pages; `ie_shim.js` and the `$.browser.msie` branch are IE-only. `datepair` and
  `jquery.timepicker` are only needed by `utils/date_utils.js`, whose kept users should be
  rechecked once `container_subviews.js` is gone.
* **`cms/djangoapps/pipeline_js/js/xmodule.js`** bundles full TinyMCE, CodeMirror, flot, qtip and
  scrollTo into the container bundle purely to set globals for built-in XModule JS, then loads
  an empty queue. After the built-in blocks are removed, check which of those globals a
  remaining block still reads (the extracted annotatable and problem blocks reference
  `CodeMirror`; none reference `tinymce`). MathJax loading also lives here and must be kept
  somewhere. `window.RequireJS` is set here too.
* **`base_vendor`** still has to provide jQuery, jquery-migrate, `$.cookie`, Underscore,
  underscore.string, Backbone, URI, `Logger`, `edx.HtmlUtils`/`StringUtils` and RequireJS as
  page globals. `js/vendor/url.min.js` (`jQuery.url`) has no kept CMS caller; the only users
  found are LMS student-account models.
* **Inline templates.** Both iframe pages inline all 22 `CONTAINER_TEMPLATES` plus
  `image-modal`. After the cleanup above the unit embed needs about ten and the edit iframe
  about eight. Importing them with `text!`/raw-loader from the bundle would remove the
  Python-side list.
* **`container_chromeless.html` and `container_editor.html` duplicate** the head, console-capture
  script, CSS groups and RequireJS bootstrap of `base.html`. A shared minimal base would cut
  about 100 lines of Mako.

### Not finished or not checked

* No browser run. Every "inert in the iframe" claim rests on reading the templates and JS.
* The split_test unit path (`isSplitTestContentPage`) was read only far enough to see that it is
  the one case where add-component widgets and paste still run inside the iframe.
* The library_content (legacy randomized block) author view inside the unit iframe was not
  traced; `lms/templates/studio_render_children_view.html` and
  `studio_render_paged_children_view.html` contain `.add-xblock-component` and
  `.paste-component` hooks that `pages/container.js` binds to.
* LMS-side users of the shared vendor files were only confirmed to exist, not audited.
* `cms/templates/widgets/*.html` (built-in editor widgets) were read only for the JS they load;
  their own liveness belongs to the built-in blocks and templates passes.
* Translations (`conf/locale`, `djangojs` catalogs) for strings in the dead JS were not
  inventoried.
