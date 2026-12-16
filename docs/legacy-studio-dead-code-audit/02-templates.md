# 02: Studio (CMS) templates, server-side and client-side

Audit pass 2 of 7. Area: every template the CMS can render. Repo:
`openedx-platform` at `kdmccormick/legacy-studio-cleanup` (2f56e780d2f). Nothing was modified.

All paths are relative to `openedx-platform/` unless they start with `frontend-app-authoring/` or
`xblocks-core/`.

## Summary

* **`cms/templates/base.html` is no longer on the preview/edit path.** Neither kept page inherits
  it: `container_chromeless.html` (unit embed) and `container_editor.html` (`/action/edit`) are
  both standalone documents. The only live users of `base.html` are `404.html` and `500.html`.
  Every other child of `base.html` is dead or needs a decision, so `base.html` plus its seven
  widgets (header, user dropdown, footer, sock, sock links, segment, deprecated-key warning) can be
  shrunk to whatever a 404/500 page needs. With `context_course` always absent, about 160 of the
  252 lines of `widgets/header.html` are already unreachable.
* **Five top-level Mako pages are dead:** `import.html` and `export.html` have no renderer at all
  (the handlers redirect to the MFE); `course-create-rerun.html` and `library.html` are still
  rendered by live views but are dead by decree (MFE has `/course_rerun/:courseId`; legacy library
  authoring is being removed). `component.html` is only rendered for `student_view`, which no
  client requests any more. About 740 lines.
* **38 of the 84 non-mock underscore templates in `cms/templates/js/` are dead (about 1,700
  lines)**, and 11 more are dead via the built-in video block: the whole course-outline modal family, assets, course updates/handouts, team member,
  paging header, and four with no user of any kind. `copy-clipboard-button` is shipped to every
  iframe via `CONTAINER_TEMPLATES` but nothing loads it. Ten of the 26 `mock/` spec fixtures
  (about 1,220 lines) are dead with them.
* **The built-in video editor templates are dead via built-in blocks:** `widgets/tabs-aggregator.html`,
  `widgets/tabs/metadata-edit-tab.html`, `widgets/video/transcripts.html`, and the 11 underscore
  templates under `cms/templates/js/video/` (about 350 lines). `widgets/video/codemirror-edit.html`
  has no user at all. `widgets/source-edit.html` (LaTeX "high level source") is reachable only
  through a context variable that only `_BuiltinHtmlBlockMixin` supplies.
* **The XModule metadata editor is still alive**, because non-extracted blocks (`conditional`,
  `split_test`, `itembank`, `library_content`, `randomize`, custom tags, and so on) still render
  `widgets/metadata-edit.html` and friends as their `studio_view` inside the `/action/edit`
  iframe. That keeps 10 underscore templates and `metadata.js` alive.
* **Three Django-rendered Studio pages have no MFE replacement and need a decision:**
  `export_git.html` ("Export to Git", behind `ENABLE_EXPORT_GIT`), `registration/activation_*.html`
  (`/activate/<key>` on the Studio domain), and `error.html` (`/not_found`, `/server_error`; the
  `not_found` view cannot even be called from its URL).
* **Dev-only templates are dead weight:** `ux/reference/**` (581 lines, last page of a UX
  reference that is otherwise gone), `dev/dev_mode.html`, and `cms/templates/fragments/**` (no CMS
  view uses `EdxFragmentView` standalone pages).
* Stale configuration: `cms/envs/common.py:300` adds `cms/djangoapps/pipeline_js/templates` to
  `MAKO_TEMPLATE_DIRS_BASE`, a directory that does not exist. `_BuiltinHtmlBlockMixin.mako_template`
  (`xmodule/html_block.py:164`) names `widgets/html-edit.html`, which does not exist in the CMS.
* Kept templates carry a lot that an iframe does not need: Segment and Hotjar snippets, seven
  page-level underscore templates whose target elements do not exist in the chromeless page,
  the `image-modal` template (built-in HTML block only), dead `uses_bootstrap` branches, and
  per-block duplicated `<script type="text/template">` tags in `studio_xblock_wrapper.html`.

## How CMS template lookup works (needed to read the rest)

* Mako engine `mako`, namespace `main` (`openedx/envs/common.py:470-482`,
  `cms/envs/common.py:299-300`). Lookup dirs in the CMS, in order: `cms/templates`,
  `common/templates`, `common/djangoapps/pipeline_mako/templates`, `common/static`,
  `openedx/core/djangoapps/cors_csrf/templates`, `openedx/core/djangoapps/dark_lang/templates`,
  `openedx/core/lib/license/templates`, `cms/djangoapps/pipeline_js/templates` (does not exist),
  plus theme dirs.
* Mako engine `preview`, namespace `lms.main` (`cms/envs/common.py:313-326`). Same list but with
  `lms/templates` first, plus `lms/djangoapps/teams/templates` and
  `openedx/features/course_experience/templates`. This is how Studio renders LMS templates.
  `MakoService.render_lms_template` uses it; `render_cms_template` uses `main`
  (`common/djangoapps/edxmako/services.py:11-20, 50-73`). The preview runtime's service is
  `MakoService(namespace_prefix='lms.')` (`cms/djangoapps/contentstore/views/preview.py:189`); the
  `studio_view` runtime's is plain `MakoService()` (`cms/djangoapps/contentstore/utils.py:1276`).
* Django engine `django` (`openedx/envs/common.py:444-469`). In the CMS its `DIRS` are overwritten
  with the Mako dir list (`cms/envs/common.py:312`), and its loaders include
  `MakoAppDirectoriesLoader`, so any installed app's `templates/` dir also resolves.
  `settings.DEFAULT_TEMPLATE_ENGINE` is this engine.
* `<%static:include path="..."/>` (`common/djangoapps/pipeline_mako/templates/static_content.html:86-108`)
  reads raw files from `DEFAULT_TEMPLATE_ENGINE['DIRS']`. That is why `js/<name>.underscore`
  resolves to `cms/templates/js/` and `common/templates/image-modal.underscore` resolves under
  `common/static/`.
* `cms/static/templates` is a symlink to `../templates/js`. It is not a second set of files.
  RequireJS/webpack `text!templates/<name>.underscore` resolves through the webpack module dir
  `cms/templates/js` (`webpack.common.config.js:625-628`) to the same files.

## Findings

### A. Complete list of Python render sites in the CMS

Searched `render_to_response`, `render_to_string`, `render_to_fragment`, `render_django_template`,
`render_cms_template`, `render_lms_template`, `render_template(`, `get_template(`,
`render(request`, `TemplateView`, `template_name =` across `cms/`, `xmodule/`, `common/`,
`openedx/`. Every other legacy handler in `cms/djangoapps/contentstore/views/` now redirects to
the MFE.

| Template | Rendered at | Status |
| --- | --- | --- |
| `container_chromeless.html` | `views/component.py:196` (`container_embed_handler`) | kept root |
| `container_editor.html` | `views/block.py:397` (`xblock_edit_view`) | kept root |
| `studio_xblock_wrapper.html` | `views/preview.py:386` (`_studio_wrap_xblock`) | kept |
| `html_error.html` | `views/block.py:256`, `views/preview.py:404` | kept |
| `component.html` | `views/block.py:333` (only when `view_name == student_view`) | see B |
| `404.html`, `500.html` | `views/error.py:44, 50` | kept roots |
| `error.html` | `views/error.py:33, 38` | see D |
| `library.html` | `views/library.py:303` | dead by decree |
| `course-create-rerun.html` | `views/course.py:374` | dead by decree |
| `export_git.html` | `views/export_git.py:52` | see D |
| `dev/dev_mode.html` | `views/dev.py:12` | dev only |
| `visibility_editor.html` | `cms/lib/xblock/authoring_mixin.py:41` | see B |
| `structured_tags_block.html` | `cms/lib/xblock/tagging/tagging.py:66` | see D |
| `library-block-author-preview-header.html` | `xmodule/library_content_block.py:182` | see D |
| `widgets/*.html` | `mako_template` attributes in `xmodule/*.py` | see C |
| `emails/*.txt` | `cms/djangoapps/course_creators/admin.py:159-190`, `cms/djangoapps/cms_user_tasks/tasks.py:41-44` | must stay |
| `registration/activation_*.html` | `common/djangoapps/student/views/management.py:751, 762` | see D |
| any path (`ux/reference/**`) | `openedx/core/djangoapps/debug/views.py:57`, routed at `cms/urls.py:314` under `DEBUG` only | dev only |
| `fragments/standalone-page-bootstrap.html` | `openedx/core/djangoapps/plugin_api/views.py:135` | see B |

### B. Top-level `cms/templates/*.html` and subdirectories

| File (lines) | Verdict | Evidence and what goes with it |
| --- | --- | --- |
| `404.html` (27) | MUST STAY | `handler404 = render_404` (`cms/urls.py:43`), also routed at `cms/urls.py:333`. Inherits `base.html`. |
| `500.html` (36) | MUST STAY | `handler500 = render_500` (`cms/urls.py:44`), `cms/urls.py:334`. Inherits `base.html`. |
| `base.html` (201) | MUST STAY, but only for 404/500 | Inherited by `404.html`, `500.html`; by dead `library.html`, `import.html`, `export.html`, `course-create-rerun.html`; by `error.html`, `export_git.html`, `registration/*` (section D); by dev-only `dev/dev_mode.html`, `ux/reference/**`, `fragments/standalone-page-bootstrap.html`. Not inherited by either container template. See Breadcrumbs for what it could drop. |
| `container_chromeless.html` (272) | MUST STAY | Unit embed root. |
| `container_editor.html` (130) | MUST STAY | `/xblock/<key>/action/edit` root. |
| `studio_xblock_wrapper.html` (311) | MUST STAY | Wraps every block in `container_preview` / `reorderable_container_child_preview`. Dead branches inside it are listed in Breadcrumbs. |
| `html_error.html` (26) | MUST STAY | Fallback fragment when a block fails to render. Also asserted in `common/djangoapps/edxmako/tests.py:153`. |
| `component.html` (40) | PROBABLY DEAD | Only rendered when `xblock_view_handler` is asked for `student_view` (`views/block.py:260-262, 332-342`; the comment says "Only the 'Pages' view uses student view in Studio"). The legacy Pages page is gone. No JS under `cms/static/js` (outside specs) requests `student_view`; the MFE's only `student_view` use is the v2 API `/api/xblock/v2/...` (`frontend-app-authoring/src/library-authoring/LibraryBlock/LibraryBlock.tsx:50`). Unchecked: third-party clients calling `GET /xblock/<key>/student_view` with `Accept: application/json`. Goes with it: the `is_pages_view` branches in `views/block.py` and `views/preview.py:321`, and `display_name_only` for `static_tab` (`preview.py:161`). Note the brief lists `student_view` as kept; the handler can keep returning the bare fragment without this wrapper. |
| `course-create-rerun.html` (160) | DEAD | Rendered by `course_rerun_handler` (`views/course.py:361-374`, routed `cms/urls.py:122`). MFE replacement exists: `frontend-app-authoring/src/index.jsx:105`. Dead with the view. Goes with it: `get_course_rerun_context` if the REST API does not share it (the v1 `course_rerun` API does; check), `js/views/course_rerun`, `js/spec/views/pages/course_rerun_spec.js`, `js/mock/mock-create-course-rerun.underscore`. |
| `export.html` (214) | DEAD | No Python renderer. `export_handler` redirects HTML requests to the MFE (`views/import_export.py:383`). Searched `export.html`, `'export'` template names. Uses `<%block name="requirejs">` to load `js/factories/export`. |
| `import.html` (194) | DEAD | No Python renderer. `import_handler` redirects (`views/import_export.py:106`). It is the only user of the `Import` webpack entry (`webpack.common.config.js:101`). |
| `library.html` (131) | DEAD | Legacy library authoring page. Rendered by `library_blocks_view` for HTML requests (`views/library.py:303`). Only user of webpack entry `js/factories/library` (`webpack.common.config.js:105`). The JSON branch of the same view (`library.py:287-296`) is separate and belongs to the API pass. |
| `library-block-author-preview-header.html` (43) | NEEDS DECISION | See D. |
| `structured_tags_block.html` (33) | NEEDS DECISION | See D. |
| `visibility_editor.html` (129) | PROBABLY DEAD | `AuthoringMixin.visibility_view` (`cms/lib/xblock/authoring_mixin.py:31-45`), served by `xblock_view_handler` for `visibility_view` (`views/block.py:242`). The only requester is `editVisibilitySettings` in `cms/static/js/views/pages/container.js:760-768`, bound to `.access-button` (line 29). In iframe mode the wrapper's `a.access-button` posts `manageXBlockAccess` to the MFE and returns (`container.js:508-528`); the MFE handles it natively (`frontend-app-authoring/src/course-unit/xblock-container-iframe/hooks/useMessageHandlers.tsx:50`). The other `.access-button` is in `xblock-access-editor.underscore` (class `unit-container access-button`), which renders into `.wrapper-xblock-field`, an element the chromeless page does not have. Unchecked: whether any split_test path still shows a bare access button. Test: `cms/lib/xblock/test/test_authoring_mixin.py`. |
| `error.html` (33) | NEEDS DECISION | See D. |
| `export_git.html` (71) | NEEDS DECISION | See D. |
| `admin/base_site.html` (23) | MUST STAY | Django template; overrides Django admin's `admin/base_site.html` because `cms/templates` is first in the Django engine dirs. Django admin is out of scope. |
| `dev/dev_mode.html` (5) | DEAD | `cms/djangoapps/contentstore/views/dev.py:10-12`, routed only by `cms/urls_dev.py:13`, imported only under `DEBUG` (`cms/urls.py:293-297`). Renders one sentence inside `base.html`. Goes with it: `views/dev.py`, `cms/urls_dev.py`. |
| `emails/course_creator_*.txt` (6 files, 29) | MUST STAY | Course-creator admin emails. Backend, not frontend. |
| `emails/user_task_complete_email*.txt` (2 files, 47) | MUST STAY | Import/export completion email (`cms/djangoapps/cms_user_tasks/tasks.py:41-44`). |
| `fragments/standalone-page-bootstrap.html` (13), `fragments/standalone-page-fragment.html` (15) | PROBABLY DEAD | Only named by `EdxFragmentView.render_standalone_response` (`openedx/core/djangoapps/plugin_api/views.py:135`). No in-repo `EdxFragmentView` subclass is routed in the CMS: the subclasses are in `lms/`, `openedx/features/`, and `dark_lang`, and the CMS `update_lang/` URL is a redirect to the LMS (`cms/urls.py:92`). Unchecked: third-party CMS plugins (`get_plugin_url_patterns(ProjectType.CMS)`, `cms/urls.py:406`). The bootstrap page also points at `css/bootstrap/studio-main.css`, used by nothing else but `ux/reference`. The LMS has its own copies under `lms/templates/fragments/`. |
| `registration/activation_complete.html` (40), `registration/activation_invalid.html` (29) | NEEDS DECISION | See D. |
| `ux/reference/index.html` (29), `ux/reference/v1/course-settings.html` (11), `ux/reference/bootstrap/course-settings.html` (14), `ux/reference/fragments/course-settings.html` (527) | DEAD | Static UX mock-ups of the legacy Schedule & Details page. Reachable only through `show_reference_template` at `/template/<path>` under `DEBUG` (`cms/urls.py:311-315`). The view itself is shared with the LMS (`lms/urls.py:966`) and stays; these four files are its only CMS content. Also the only users (with `fragments/standalone-page-bootstrap.html`) of `css/bootstrap/studio-main.css`, so `cms/static/sass/bootstrap/` probably goes with them (Sass pass to confirm). |

### C. `cms/templates/widgets/`

Base-page chrome (reached only through `base.html`, so today only through 404/500 and the dead
or undecided pages):

| File (lines) | Verdict | Evidence |
| --- | --- | --- |
| `header.html` (252) | MUST STAY in reduced form | `base.html:120`. Lines 28-185 are inside `% if context_course:` (course title, Content / Settings / Tools menus). The language selector (lines 189-214) is not gated on a course and stays. 404/500 are rendered with an empty context (`views/error.py:44, 50`), so that block is reachable only from the pages in section D and the dead pages. It contains the only link to `export_git` (`header.html:156`) and `reverse()` calls to a dozen legacy handlers. |
| `user_dropdown.html` (29) | MUST STAY (with header) | `header.html:225`. Unused imports: `reverse`, `set_custom_attribute`, `GlobalStaff`. |
| `footer.html` (64) | MUST STAY (with base) | `base.html:153`. |
| `sock.html` (38), `sock_links.html` (43), `sock_links_extra.html` (12) | MUST STAY only if 404/500 keep the help sock | `base.html:150-152` for authenticated users, plus webpack entry `js/sock` (`base.html:183`). `sock_links_extra.html` is an empty theming hook. Links point at docs.edx.org and edx.org courses. Candidate to drop from error pages. |
| `segment-io.html` (37), `segment-io-footer.html` (52) | MUST STAY | `segment-io.html` is included by `base.html:83`, `container_chromeless.html:90`, `container_editor.html:68`. It defines the dummy `window.analytics` that legacy JS calls, so it cannot just be dropped from the iframes without checking `analytics.track` callers. `segment-io-footer.html` is only in `base.html:192`. |
| `deprecated-course-key-warning.html` (49) | PROBABLY DEAD | `base.html:140`, with `course=context_course`. Shows only when a course with a deprecated key is in context. 404/500 have no course. Reachable only from `export_git.html`, `course-create-rerun.html`, `library.html`. Dies with those. |

XModule editor widgets (rendered as a block's `studio_view`, shown in the `/action/edit` iframe):

| File (lines) | Verdict | Evidence |
| --- | --- | --- |
| `metadata-edit.html` (67) | MUST STAY | `mako_template` of `ConditionalBlock` (`xmodule/conditional_block.py:139`) and `ItemBankMixin` (`xmodule/item_bank_block.py:59`, so also `LegacyLibraryContentBlock`); included by the three below. Lines 39-65 (`% if show_deprecated_warning:`) are dead: nothing passes `show_deprecated_warning`, and the block references an undefined `library_url`. Lines 24, 32-37 depend on `enable_latex_compiler`, see `source-edit.html`. |
| `metadata-only-edit.html` (2) | MUST STAY | `SplitTestBlock` (`xmodule/split_test_block.py:154`). Also `_BuiltInWordCloudBlock`, `_BuiltInLTIBlock` (dead). |
| `raw-edit.html` (6) | MUST STAY | `EditingMixin.mako_template` (`xmodule/editing_block.py:28`), live through `CustomTagTemplateBlock`/`CustomTagBlock` (`xmodule/template_block.py:21-67`). Also `_BuiltInAnnotatableBlock` (dead). |
| `sequence-edit.html` (4) | PROBABLY DEAD | `VerticalBlock.mako_template` (`xmodule/vertical_block.py:70`), inherited by `WrapperBlock`. Nothing in the UI asks for a vertical's `studio_view`: the wrapper template shows "View", not "Edit", for blocks with children (`studio_xblock_wrapper.html`, `show_inline`), and the MFE edits units natively. Unchecked: a direct hit on `/xblock/<vertical>/action/edit`. |
| `source-edit.html` (159) | DEAD VIA BUILT-IN BLOCKS | Included by `metadata-edit.html:36` only when `enable_latex_compiler` is truthy. The only code that puts `enable_latex_compiler` in the context is `_BuiltinHtmlBlockMixin.get_context` (`xmodule/html_block.py:213`). Searched `enable_latex_compiler`, `source-edit`, `hls-`. The `source_code` and `use_latex_compiler` fields remain on blocks; only this editor goes. |
| `tabs-aggregator.html` (21) | DEAD VIA BUILT-IN BLOCKS | `_BuiltInVideoBlock.mako_template` (`xmodule/video_block/video_block.py:147`) only. |
| `tabs/metadata-edit-tab.html` (23) | DEAD VIA BUILT-IN BLOCKS | `_BuiltInVideoBlock.tabs` (`video_block.py:143`), included through `tabs-aggregator.html:15`. |
| `video/transcripts.html` (71) | DEAD VIA BUILT-IN BLOCKS | `_BuiltInVideoBlock.tabs` (`video_block.py:138`). |
| `video/codemirror-edit.html` (33) | DEAD | No user anywhere. Searched `codemirror-edit`. |

Finding for xblocks-core: the extracted video block still declares
`tabs = [{"template": "video/transcripts.html"}, {"template": "tabs/metadata-edit-tab.html"}]` and
`js_module_name = "TabsEditingDescriptor"` (`xblocks-core/src/xblock_video/block.py:140-145`), but
its `studio_view` returns a bare `<div data-metadata=...>` (`block.py:239-252`) and never renders
them. Those attributes are dead leftovers and do not keep the platform templates alive.

Finding: `_BuiltinHtmlBlockMixin.mako_template = "widgets/html-edit.html"`
(`xmodule/html_block.py:164`) names a template that was deleted from `cms/templates/widgets/` in
e50d1cc83b7. A file of that name still exists at `lms/templates/widgets/html-edit.html` for the LMS
instructor dashboard (`lms/djangoapps/instructor/views/instructor_dashboard.py:748`); that one is
SHARED WITH LMS and out of scope.

### D. See "Needs a decision" below

`export_git.html`, `error.html`, `registration/activation_*.html`, `structured_tags_block.html`,
`library-block-author-preview-header.html`.

### E. Underscore templates, `cms/templates/js/**/*.underscore` (84 files outside `mock/`, 11 of them under `video/`)

Method: for each file, searched its basename across the repo for `loadTemplate('name')`,
`templateName: 'name'`, `text!templates/name.underscore`, `#name-tpl`, `% for template_name in`
lists, `static:include`, `readFixtures`, `installTemplate`. Then walked the RequireJS/ES import
graph from the kept entry points (`js/factories/container`, `js/factories/context_course`,
`js/factories/xblock_validation`, `js/factories/tag_count`, `js/factories/base`,
`js/views/modals/edit_xblock`, `js/models/xblock_info`). That closure is about 70 first-party JS files. A
template is alive if a file in that closure loads it and a kept Mako template ships it (or it is
imported with `text!`).

**E1. MUST STAY: shipped by `CONTAINER_TEMPLATES` (`cms/djangoapps/contentstore/views/component.py:68-76`)
and loaded by kept JS**

| Template | Loader |
| --- | --- |
| `basic-modal`, `modal-button` | `js/views/modals/base_modal.js:54-55` |
| `edit-xblock-modal`, `editor-mode-button`, `edit-title-button`, `edit-upstream-alert` | `js/views/modals/edit_xblock.js:30-31, 76, 81` |
| `upload-dialog` | `js/views/uploads.js:21` (used by `metadata.js:614-617`) |
| `add-xblock-component`, `add-xblock-component-button`, `add-xblock-component-menu`, `add-xblock-component-menu-problem`, `add-xblock-component-support-legend`, `add-xblock-component-support-level` | `js/views/components/add_xblock*.js`. In iframe mode these are only instantiated for `split_test` pages (`container.js:308-327`). |
| `xblock-string-field-editor`, `xblock-access-editor`, `publish-xblock`, `publish-history`, `tag-list`, `container-message`, `container-access` | `js/views/xblock_string_field_editor.js:29`, `js/views/xblock_access_editor.js:13`, `js/views/pages/container_subviews.js:39, 63, 118, 321, 364`. Loaded, but see Breadcrumbs: their target elements do not exist in `container_chromeless.html`. |
| `license-selector` | Listed in `CONTAINER_TEMPLATES` and in `widgets/metadata-edit.html:13`, but `js/views/license.js:4` imports the file with `text!`, so neither `<script>` tag is read. File must stay; both list entries are redundant. |

**E2. MUST STAY: shipped by other kept templates**

| Template | Shipped by | Loader |
| --- | --- | --- |
| `xblock-validation-messages`, `tag-count` | `studio_xblock_wrapper.html:34-39` | `js/views/xblock_validation.js:13`, `js/views/tag_count.js:16` |
| `metadata-editor`, `metadata-number-entry`, `metadata-string-entry`, `metadata-option-entry`, `metadata-option-public-access`, `metadata-list-entry`, `metadata-dict-entry`, `metadata-file-uploader-entry`, `metadata-file-uploader-item` | `widgets/metadata-edit.html:13-22` | `js/views/metadata.js` |
| `move-xblock-modal`, `move-xblock-list`, `move-xblock-breadcrumb` | `text!` imports | `js/views/modals/move_xblock_modal.js:19`, `js/views/move_xblock_list.js:9`, `js/views/move_xblock_breadcrumb.js:8`. Alive by import graph. In iframe mode `showMoveXBlockModal` posts to the MFE (`container.js:886-905`); the JS pass should confirm whether the legacy modal is ever shown. |

**E3. DEAD: listed but never loaded**

| Template (lines) | Evidence |
| --- | --- |
| `copy-clipboard-button` (4) | In `CONTAINER_TEMPLATES` (`component.py:74`), so shipped into every iframe. No `loadTemplate`, no `#copy-clipboard-button-tpl`, no `text!` import anywhere. |

**E4. DEAD: no user of any kind** (searched basename repo-wide)

`edit-chapter` (14), `section-name-edit` (5), `transcript-organization-credentials` (43),
`verification-access-editor` (44).

**E5. DEAD: only users are JS of removed pages, and no Mako template ships them**

| Templates | Only loader | Page |
| --- | --- | --- |
| `course-outline-modal`, `settings-modal-tabs`, `subsection-share-link-modal-tabs`, `release-date-editor`, `due-date-editor`, `self-paced-due-date-editor`, `grading-editor`, `publish-editor`, `staff-lock-editor`, `unit-access-editor`, `access-editor`, `content-visibility-editor`, `discussion-editor`, `show-correctness-editor`, `highlights-editor`, `highlights-enable-editor`, `summary-configuration-editor`, `timed-examination-preference-editor`, `embed-link-share-link-editor`, `full-page-share-link-editor` (20 files) | `js/views/modals/course_outline_modals.js` | course outline |
| `course-outline` (526 lines), `xblock-outline` | `js/views/course_outline.js:24`, `js/views/xblock_outline.js:30` | course outline |
| `course-highlights-enable`, `course-video-sharing-enable`, `course-manage-tags` | `js/views/course_highlights_enable.js`, `course_video_sharing_enable.js`, `course_manage_tags.js` | course outline |
| `asset-library`, `asset` | `js/views/assets.js:15`, `js/views/asset.js:8` | Files & Uploads |
| `asset-upload-modal` | spec only (`js/spec/views/assets_spec.js:11`) | Files & Uploads |
| `course_info_update`, `course_info_handouts` | `js/views/course_info_update.js:26`, `js/views/course_info_handout.js:23` | Updates |
| `team-member` | `js/views/manage_users_and_roles.js:141` | Course Team |
| `list` | `js/views/list.js:33`, which nothing in the kept closure imports | textbooks / group configurations lists |
| `paging-header` | `js/views/paging_header.js:7`, used by `paged_container.js`, `assets.js`, `library_container.js` | legacy library page, assets |

None of these loaders is in the kept import closure, and none of the names appears in any
remaining `% for template_name in` list. Total for E3 to E5: 38 files, about 1,700 lines. The JS
pass owns the verdict on the loader files; if any of them turns out to be alive, its template is
too.

**E6. DEAD VIA BUILT-IN BLOCKS: `cms/templates/js/video/**` (11 files, 232 lines)**

`video/metadata-translations-entry`, `video/metadata-translations-item`,
`video/transcripts/file-upload`, `video/transcripts/metadata-videolist-entry`, and the seven
`video/transcripts/messages/transcripts-*.underscore`. The only template that ships them is
`widgets/video/transcripts.html:11-26`, which only `_BuiltInVideoBlock` renders. Their JS
(`js/views/video/**`) is still in the kept import closure because `js/views/metadata.js` imports
it unconditionally, so the JS pass needs to cut that import when these go. Specs:
`cms/static/js/spec/video/**`.

**E7. `cms/templates/js/mock/*.underscore` (26 spec fixtures, 1,879 lines)**

| Fixture | Verdict | Used by |
| --- | --- | --- |
| `mock-paged-container-xblock` (228), `mock-settings-page` (239), `mock-unit-page` (47) | DEAD | Nothing. Searched basenames. |
| `mock-course-outline-page` (71), `mock-course-rerun-notification` (24) | DEAD | `js/spec/views/pages/course_outline_spec.js:19-20` only |
| `mock-create-course-rerun` (115) | DEAD | `js/spec/views/pages/course_rerun_spec.js:29` only |
| `mock-index-page` (221) | DEAD | `js/spec/views/pages/index_spec.js:9` only (legacy home page) |
| `mock-outline` (28) | DEAD | `js/spec/utils/drag_and_drop_spec.js:8` only; `utils/drag_and_drop` is not in the kept closure |
| `mock-container-paged-xblock` (228), `mock-xblock-paged` (21) | PROBABLY DEAD | `js/spec/views/pages/container_spec.js:871-872`, the paged-container (legacy library) half of that spec |
| The other 16 | MUST STAY while their specs do | `container_spec.js`, `container_subviews_spec.js`, `edit_xblock_spec.js`, `xblock_editor_spec.js`, `xblock_spec.js`, `move_xblock_spec.js`, `baseview_spec.js`, `base_modal_spec.js`, `cms.runtime.v1_spec.js` |

Dead fixtures: 10 files, about 1,220 lines.

### F. Shared templates the CMS resolves

`common/templates/`:

| File | Verdict | Evidence |
| --- | --- | --- |
| `xblock_wrapper.html` (12) | MUST STAY | `wrap_xblock` / `wrap_xblock_aside` (`openedx/core/lib/xblock_utils/__init__.py:157, 226`), used by both Studio runtimes (`views/block.py:224-240`, `views/preview.py:165-187`). Shared with LMS. |
| `xmodule_shim.html` (9) | DEAD | No reference anywhere (searched `xmodule_shim`). `shim_xmodule_js` (`xmodule/x_module.py:195-205`) adds the webpack bundle directly. Not used by the LMS either. |
| `xblock_v2/xblock_iframe.html` (504) | MUST STAY | `openedx/core/djangoapps/xblock/rest_api/views.py:164`; the MFE's v2-library block previews. Hard-codes `/static/studio/css/studio-main-v1.css` (line 119), which pins that stylesheet name. |
| `mathjax_include.html` (104) | SHARED WITH LMS | Included only by `lms/templates/**`. No CMS user. |
| `edxnotes_wrapper.html` (23) | SHARED WITH LMS | `lms/djangoapps/edxnotes/decorators.py:50`. |
| `admin/student/loginfailures/change_form_template.html` | MUST STAY | Django admin (`common/djangoapps/student/admin.py:608`). |
| `emails/**`, `student/edx_ace/**` | SHARED WITH LMS | Account emails. |

`common/djangoapps/pipeline_mako/templates/`:

| File | Verdict | Evidence |
| --- | --- | --- |
| `static_content.html` (239) | MUST STAY, SHARED WITH LMS | Namespace `static` in every Mako page. CMS templates use only `url`, `css`, `js`, `dir_rtl`, `include`, `webpack`, and (in `header.html:240`) `get_value`. No CMS template calls `renderReact`, `require_module`, `require_module_async`, `optional_include_mako`, `certificate_asset_url`, `marketing_link`, `get_page_title_breadcrumbs`, `get_platform_name`, `get_template_path`, `is_request_in_themed_site`, `get_tech_support_email_address`, `get_contact_email_address` (searched `cms/templates`). The LMS uses them. |
| `mako/css.html`, `mako/js.html`, `mako/inline_js.html` | MUST STAY | `common/djangoapps/pipeline_mako/__init__.py:29, 64, 78`, behind `static:css` / `static:js`. |
| `test_exists.html`, `test_optional_include_mako.html` | out of scope | Test fixtures of `pipeline_mako`. |

`common/static/common/templates/` (reachable by `static:include` and `text!common/templates/...`):

| File | Verdict | Evidence |
| --- | --- | --- |
| `components/system-feedback.underscore` | MUST STAY | `common/static/common/js/components/views/feedback.js`, in the kept closure. |
| `image-modal.underscore` | SHARED WITH LMS; the CMS includes are DEAD VIA BUILT-IN BLOCKS | Included by `container_chromeless.html:97-99`, `container_editor.html:76-78`, `library.html:24-26`. Read only by `xmodule/js/src/html/imageModal.js:15`, which ships in the built-in `HtmlBlockDisplay` bundle (`webpack.builtinblocks.config.js:29-34`). `xblocks-core` has no reference to `image-modal`. The LMS still includes it (`lms/templates/courseware/courseware-chromeless.html:24`). |
| `components/paging-header.underscore`, `paging-footer.underscore`, `paginated-view.underscore`, `search-field.underscore`, `tab.underscore`, `tabbed_view.underscore`, `tabpanel.underscore` | SHARED WITH LMS | Loaded by `common/static/common/js/components/views/*`. In the CMS only the dead `paged_container.js` / `library_container.js` / `assets.js` reach the paging ones. |

`openedx/**/templates` in the CMS Mako path:

| Dir | Verdict | Evidence |
| --- | --- | --- |
| `openedx/core/lib/license/templates/` (`license.html`, `license_wrapper.html`) | MUST STAY, SHARED WITH LMS | `wrap_with_license` (`openedx/core/lib/license/wrapper.py:13`), added to the preview wrappers when `settings.LICENSING` (`views/preview.py:190-192`). |
| `openedx/core/djangoapps/cors_csrf/templates/` | SHARED WITH LMS | `xdomain_proxy` view is routed only in `lms/urls.py:929`. On the CMS path but unused there. |
| `openedx/core/djangoapps/dark_lang/templates/` | SHARED WITH LMS | `PreviewLanguageFragmentView` is LMS-only; the CMS redirects `update_lang/`. On the CMS path but unused there. |

`lms/templates/` rendered by Studio through the `preview` engine:

| File | Verdict | Evidence |
| --- | --- | --- |
| `studio_render_children_view.html` (30) | MUST STAY (Studio-only, lives in `lms/templates`) | `StudioEditableBlock.render_children` (`xmodule/studio_editable.py:40`), used by the author views of vertical, split_test, itembank, library_content, conditional. Contains the "Paste Component" markup. |
| `split_test_author_view.html` (40) | MUST STAY (Studio-only) | `SplitTestBlock.author_view` (`xmodule/split_test_block.py:336`). |
| `studio_render_paged_children_view.html` (24) | PROBABLY DEAD | Only `LibraryRoot.render_children` (`xmodule/library_root_xblock.py:109`), the paged block list of the legacy library page. Its JS consumer is `cms/static/js/views/paged_container.js:161-189`, reached only from `js/factories/library`. Dies with `library.html`. Unchecked: nothing stops `/container_embed/<library usage key>` from being requested by hand. |
| `vert_module.html`, `conditional_ajax.html`, `conditional_block.html`, `split_test_staff_view.html`, `split_test_student_view.html`, `seq_block.html`, `hidden_content.html`, `module-error.html` | SHARED WITH LMS | Student-view templates. Studio renders `vert_module.html` (itembank, vertical student view), `conditional_ajax.html`, `module-error.html` in previews. |
| `word_cloud.html`, `poll.html`, `annotatable.html`, `lti.html`, `lti_form.html`, `video.html`, `problem*.html`, and other built-in block templates | SHARED WITH LMS (and dead via built-in blocks on both sides) | Rendered only from `_BuiltIn*` classes. Out of scope here; the built-in-blocks pass should own them. |

`xmodule/**/templates`: the only such directory is `xmodule/templates/` (`about/`, `html/`,
`item_bank/`, `problem/`, `test/`). These are YAML boilerplate definitions for
`ResourceTemplates`, not render templates. Not audited here.

### G. Templates rendered by external XBlocks through Studio by name

* `xblocks-core` (latest `main`, fbfd878): no use of the `mako` service, `render_lms_template`,
  `render_cms_template`, `edxmako`, or any platform `.underscore` (searched `src/`). The extracted
  blocks' `studio_view`s use their own `ResourceLoader` templates (for example
  `xblock_annotatable/templates/annotatable_editor.html`), raise `NotImplementedError` (HTML), or
  return a bare div (video). The capa `system.render_template(...)` calls resolve to the block's
  own capa templates. So the extracted blocks keep no platform template alive.
* Local clones `xblock-skill-tagging`, `xblocks-extra`, `DoneXBlock`, `completion`: no hits for the
  same searches.
* **Not checked:** the installed third-party XBlocks. The workspace venv has only docs
  dependencies, so `XBlock`, `xblock-utils`, `edx-ora2`, `xblock-lti-consumer`,
  `xblock-drag-and-drop-v2` and friends were not available to grep. From memory (unverified),
  `xblock.utils.studio_editable.StudioContainerXBlockMixin.render_children` renders
  `studio_render_children_view.html` by name through the runtime's `mako` service. If so, that is
  one more reason `lms/templates/studio_render_children_view.html` must stay, and it is the main
  by-name dependency to confirm before touching that file.

### H. Helpers and settings used only by dead templates

| Thing | Verdict | Evidence |
| --- | --- | --- |
| `cms/envs/common.py:300`, `MAKO_TEMPLATE_DIRS_BASE.append(CMS_ROOT / 'djangoapps' / 'pipeline_js' / 'templates')` | DEAD | The directory does not exist (`cms/djangoapps/pipeline_js/` holds only `__init__.py` and `js/`). |
| `uses_bootstrap` branches in `base.html:77-81`, `container_chromeless.html:82-86`, `container_editor.html:62-66` | DEAD in the CMS | In the CMS only `show_reference_template` sets `uses_bootstrap` (`openedx/core/djangoapps/debug/views.py:31-35`). The variable is live in the LMS. |
| Webpack entries `Import`, `js/factories/library`, `CourseOrLibraryListing` (`webpack.common.config.js:101-105`) | DEAD (JS pass to confirm) | `Import` is used only by `import.html:191`; `js/factories/library` only by `library.html:30`; `CourseOrLibraryListing` by no template at all (searched `CourseOrLibraryListing`, `renderReact` in `cms/`). |
| Webpack entry `js/sock` | lives only as long as `base.html` keeps the sock | `base.html:183`. |
| `get_libraries_list_url` (`cms/djangoapps/contentstore/utils.py:503`) as a template helper | goes with its templates | Template users are `library.html` and `library-block-author-preview-header.html` only. Check Python callers before removing. |
| `online_help_token` defs | DEAD in `container_editor.html:20-24` | That template does not inherit `base.html`, so nothing calls the def. The defs in `library.html`, `import.html`, `export.html`, `course-create-rerun.html` die with those pages. `help_tokens.context_processor` itself stays (`header.html:221, 236`). |
| `cms/djangoapps/contentstore/views/dev.py`, `cms/urls_dev.py` | DEAD | Only serve `dev/dev_mode.html`. |
| Unused Mako imports in `container_editor.html:12-19` (`_`, `CUSTOM_RELATIVE_DATES`, `branding_api`, `xblock_type_display_name`, `RELEASE_LINE`) | DEAD | None is referenced in the template body. |
| `xblock_type_display_name`, `xblock_studio_url`, `determine_label`, `get_editor_page_base_url`, `is_visible_to_specific_partition_groups`, `use_new_pdf_editor`, `use_video_gallery_flow`, `PageLevelMessages` | MUST STAY | Used by `container_chromeless.html` and `studio_xblock_wrapper.html`. |

Tests that exist for dead or undecided templates: `cms/djangoapps/contentstore/tests/test_export_git.py`
(export_git page), the HTML-page parts of `cms/djangoapps/contentstore/tests/test_libraries.py`
and `cms/djangoapps/contentstore/views/tests/test_course_index.py`,
`cms/lib/xblock/test/test_authoring_mixin.py` (visibility editor),
`common/djangoapps/student/tests/test_activate_account.py` (CMS activation pages).

## Must stay

Exactly what the kept roots pull in.

**Unit embed, `container_embed_handler` -> `container_chromeless.html`** (standalone, no
inheritance):

* `static_content.html` namespace (`url`, `css`, `js`, `dir_rtl`, `include`, `webpack`).
* `widgets/segment-io.html` (line 90).
* Underscore templates: all 22 names in `CONTAINER_TEMPLATES` (lines 92-96) plus
  `common/templates/image-modal.underscore` (lines 97-99).
* CSS groups `style-vendor`, `style-vendor-tinymce-content`, `style-vendor-tinymce-skin`,
  `style-main-v1`, `course-unit-mfe-iframe-bundle`; `js/vendor/timepicker/jquery.timepicker.css`.
* JS: `js/i18n/<lang>/djangojs.js`, `base_vendor` group, webpack `commons`,
  `cms/js/require-config.js`, webpack `js/factories/context_course`, RequireJS `js/factories/base`,
  webpack `js/factories/container`.
* Python-side imports: `PageLevelMessages`, `branding_api.get_favicon_url`,
  `xblock_type_display_name`, `CUSTOM_RELATIVE_DATES`, `RELEASE_LINE`.

**Block previews, `xblock_view_handler`** (`container_preview`,
`reorderable_container_child_preview`, `author_view`, and `studio_view`):

* `common/templates/xblock_wrapper.html` around every block and aside.
* `cms/templates/studio_xblock_wrapper.html` around every block in container views, which ships
  `js/xblock-validation-messages.underscore` and `js/tag-count.underscore` and loads webpack
  `js/factories/xblock_validation` and `js/factories/tag_count`.
* `cms/templates/html_error.html` on render failure.
* `openedx/core/lib/license/templates/license_wrapper.html` and `license.html` when
  `settings.LICENSING`.
* From `lms/templates` through the `preview` engine: `studio_render_children_view.html`,
  `split_test_author_view.html`, `vert_module.html`, `conditional_ajax.html`, `module-error.html`,
  and the other student-view templates of non-extracted blocks.
* `cms/templates/library-block-author-preview-header.html` for a legacy `library_content` block
  viewed as the page root (section "Needs a decision").
* `cms/templates/structured_tags_block.html` when asides are enabled (same section).
* For `studio_view` of non-extracted XModule-style blocks: `widgets/metadata-edit.html`,
  `widgets/metadata-only-edit.html`, `widgets/raw-edit.html`, and the ten underscore templates
  `metadata-edit.html` ships (`metadata-editor`, eight `metadata-*`, `license-selector`).

**Block edit view, `xblock_edit_view` -> `container_editor.html`** (standalone):

* Same `static_content.html` helpers, `widgets/segment-io.html` (line 68), the 22
  `CONTAINER_TEMPLATES` and `image-modal`, same CSS groups, same base JS, webpack
  `js/factories/container`, then RequireJS `js/models/xblock_info` and
  `js/views/modals/edit_xblock`. It then fetches the block's `studio_view` through
  `xblock_view_handler`, so everything in the previous list's last bullet applies.

**404 and 500, `render_404` / `render_500` -> `404.html`, `500.html` -> `base.html`:**

* `widgets/segment-io.html`, `widgets/header.html` -> `widgets/user_dropdown.html`,
  `widgets/deprecated-course-key-warning.html` (renders nothing here),
  `widgets/sock.html` -> `widgets/sock_links.html` -> `widgets/sock_links_extra.html` (signed-in
  users only), `widgets/footer.html`, `widgets/segment-io-footer.html`.
* CSS groups `style-vendor`, both tinymce groups, `style-main-v1`. JS: jsi18n, `base_vendor`,
  `commons`, `require-config.js`, `js/factories/base`, webpack `js/sock`, plus Hotjar and Beamer
  snippets.

**Other things in this area that stay:** `admin/base_site.html`, `emails/*.txt` (8 files),
`common/templates/xblock_v2/xblock_iframe.html`, `pipeline_mako/templates/mako/*.html`,
`static_content.html`.

## Needs a decision

* **`export_git.html` (71 lines) and the `export_git` view.** Django-rendered Studio page, routed
  only when `ENABLE_EXPORT_GIT` is on (`cms/urls.py:246-251`, default off). The MFE has no
  equivalent (searched `export_git`, `giturl`, "Export to Git" in `frontend-app-authoring/src`:
  nothing). Its only entry point is the Tools menu in `widgets/header.html:156`, which is itself
  only shown on legacy pages with a course in context, so today the page is reachable only by
  typing the URL. By rule 1 it is suspect. Options: delete the page and keep the `git_export`
  management command, or keep as is. Test: `cms/djangoapps/contentstore/tests/test_export_git.py`.
* **`registration/activation_complete.html`, `registration/activation_invalid.html` (69 lines).**
  Rendered by `activate_account_studio` when `/activate/<key>` is hit on the Studio domain
  (`common/djangoapps/student/views/management.py:600-607, 743-768`; URL from
  `common/djangoapps/student/urls.py:15`, included at `cms/urls.py:58`). Not an authoring page and
  not in #36275, but it is a Django-rendered Studio page inheriting `base.html`. The code already
  carries a TODO saying these templates are probably unneeded if no activation traffic reaches the
  CMS (`management.py:609-610`).
* **`error.html` (33 lines) and the `not_found` / `server_error` views.** Routed at `/not_found`
  and `/server_error` (`cms/urls.py:72-73`). Nothing reverses or links to either name (searched
  `reverse('not_found'`, `reverse('server_error'`, `/not_found`, `/server_error`). `not_found` is
  declared `not_found(request, exception)` (`views/error.py:32`) but routed as a plain path, so a
  request to `/not_found` raises `TypeError` and ends up on the real 500 page. The real handlers
  use `404.html` / `500.html`. I read this as a duplicate, broken error page that is not covered
  by "Studio's 404 and 500 error pages"; recommend DEAD, but it is literally an error page so I
  am flagging it.
* **`library-block-author-preview-header.html` (43 lines).** Rendered by
  `LegacyLibraryContentBlock.author_view` when the block is the page root and has children
  (`xmodule/library_content_block.py:176-190`). The MFE's unit page does embed `library_content`
  blocks as the root of `container_embed` (it treats vertical, split_test, itembank and
  library_content as container pages: `frontend-app-authoring/src/course-unit/add-component/AddComponent.tsx:56`).
  So this is on the kept path and is "rendering of existing blocks". But its whole content is a
  deprecation banner plus a "showing N of M" sentence. Keep until Xylon, or drop the banner now.
* **`structured_tags_block.html` (33 lines) and `StructuredTagsAside`.** The pre-Tagging-v2
  "structured tags" aside (`cms/lib/xblock/tagging/tagging.py:17-71`, entry point
  `pyproject.toml:470-471`). It renders into the `author_view` of problem blocks in the unit embed
  when `StudioConfig.asides_enabled` (`views/preview.py:108-121`), and loads
  `js/xblock_asides/structured_tags.js` from Studio static. It is on the kept path, so not dead by
  the rules, but it is a Django-rendered legacy authoring feature that overlaps the new tagging
  system. Needs a product call.
* **`visibility_editor.html` and `component.html`.** I rated both PROBABLY DEAD (section B). The
  brief names `student_view` rendering as kept, and `visibility_view` is served by the kept
  handler, so confirm before deleting: the handler branches can stay while the wrapper template
  (`component.html`) goes, but `visibility_editor.html` is the entire content of its view.
* **Sock, Hotjar, Beamer, Segment on the error pages.** If 404/500 are the only `base.html` pages
  left, decide how much chrome they should carry (see Breadcrumbs).

## Breadcrumbs

Simplifications for the kept path, none of which should change behaviour:

* **Collapse `base.html` into the error pages.** Once the pages in "Needs a decision" are settled,
  `base.html` serves only 404/500. Blocks nobody overrides any more: `header_meta`, `view_notes`,
  `page_alert`, `modal_placeholder`, `jsextra`, `requirejs`, `page_bundle`, `header_extras`. The
  `context_course` / `context_library` branches (title lines 34-39, `ContextCourse` bootstrap
  lines 164-180, `deprecated-course-key-warning` include) can never fire. The RequireJS/webpack
  JS stack (`base_vendor`, `commons`, `require-config.js`, `js/factories/base`, `js/sock`) is
  loaded only to run the header dropdown and the sock toggle on an error page.
* **`widgets/header.html`:** delete the `% if context_course:` block (lines 28-185) and its
  imports of fifteen `get_*_url` helpers, `toggles`, `ENABLE_PAGES_AND_RESOURCES_MICROFRONTEND`,
  `has_studio_advanced_settings_access`. What remains is logo, language selector, help link, user
  dropdown, sign-in links.
* **Trim `CONTAINER_TEMPLATES`.** In `container_chromeless.html` the DOM has only
  `section.wrapper-xblock.level-page` and a loading spinner. `ContainerPage` still instantiates
  `XBlockStringFieldEditor`, `XBlockAccessEditor`, `ContainerAccess`, `MessageView`, `Publisher`,
  `PublishHistory`, `ViewLiveButtonController`, `TagList` against selectors that match nothing
  (`.wrapper-xblock-field`, `.container-access`, `.container-message`, `#publish-unit`,
  `#publish-history`, `.nav-actions`, `.unit-tags`; `container.js:71-130`). So
  `xblock-string-field-editor`, `xblock-access-editor`, `container-access`, `container-message`,
  `publish-xblock` (143 lines), `publish-history`, `tag-list` are shipped and compiled but render
  nowhere. Removing them needs the JS subviews removed first (JS pass). `copy-clipboard-button`
  and `license-selector` can leave the list today.
* **`container_editor.html` needs far fewer templates than the unit embed.** It only opens
  `EditXBlockModal`: `basic-modal`, `modal-button`, `edit-xblock-modal`, `editor-mode-button`,
  `edit-title-button`, `edit-upstream-alert`, `upload-dialog`. It receives the full container
  context (`get_container_handler_context`, including `component_templates`, ancestors, clipboard)
  and uses only `xblock_info`, `templates`, `resources`, `action_name`.
* **`image-modal-tpl`** in both container templates serves only the built-in HTML block's
  `imageModal.js`. Remove with the built-in block.
* **Analytics in iframes.** `container_editor.html:88-99` injects Hotjar; both container
  templates include `segment-io.html`. The MFE parent already has its own analytics. The dummy
  `window.analytics` object must remain if any kept JS calls `analytics.track`.
* **`uses_bootstrap`** branches in all three page templates are dead in the CMS; keep only the
  `static:css group=main_css` arm.
* **`studio_xblock_wrapper.html`:**
  * It wraps two `<script type="text/template">` tags in a `<%block name="header_extras">`
    (lines 33-40). The template inherits nothing, so the block is inert, and the two templates are
    emitted once per block (N copies with the same `id` per unit). They belong in the page
    template, once.
  * `selectable` / `is_selected` (the `header-library-checkbox`, lines 104-111 of the file) are
    never set by any caller (`views/preview.py:365-366` only read `context.get`), so that branch
    and `toggleLibraryComponent` in `container.js:42` are dead.
  * `show_preview` is only ever set false by `LibraryRoot` (`xmodule/library_root_xblock.py:88`),
    so the "preview hidden" branch dies with the legacy library page.
  * `is_loading` is only set by `LegacyLibraryContentBlock` (`library_content_block.py:193`).
* **`widgets/metadata-edit.html`:** delete lines 39-65 (`show_deprecated_warning`, never passed,
  references undefined `library_url`), and lines 24 and 32-37 with `source-edit.html` once the
  built-in HTML block is gone. Then `metadata-only-edit.html`, `raw-edit.html` and
  `sequence-edit.html` are three thin wrappers around one template.
* **`CAPTURE_CONSOLE_LOG`** `window.onerror` snippet is copy-pasted into `base.html`,
  `container_chromeless.html` and `container_editor.html`; check whether the setting is still used
  by any test harness.
* **Studio-only templates living in `lms/templates`** (`studio_render_children_view.html`,
  `split_test_author_view.html`) could move to `cms/templates` and be rendered with
  `render_cms_template`, which would shrink what the `preview` engine has to resolve.

Not finished or not verified:

* Third-party XBlocks installed in a real environment were not grepped for by-name template use
  (section G). Do this in a full platform venv:
  `rg "service\(self, .mako.\)|render_template\(|render_lms_template|render_cms_template" site-packages`.
* I did not confirm in a running system that `mako` leaves an undefined name falsy in
  `metadata-edit.html` (it relies on `mako.runtime.Undefined` being falsy, as the template has
  always done).
* JS liveness in section E rests on my own import-graph walk (regex over `define([...])`,
  `require(...)`, `import`), not on a webpack build. The JS pass should own those verdicts.
* Translations: strings in the dead templates are extracted into the platform's `django.po` /
  `mako.po`; I did not enumerate them.

Rough size of what can go from this area: about 2,100 lines of Mako (`import`, `export`,
`library`, `course-create-rerun`, `component`, `visibility_editor`, `dev`, `ux`, `fragments`,
video/tabs/source widgets, and around 160 lines of `header.html`), about 1,930 lines of
underscore templates (E3 to E6, 49 of 84 files), and about 1,220 lines of spec fixtures (10 files). Add
about 170 lines if `export_git`, `error.html` and `registration/*` are approved for removal.
