# 07: Leftovers of legacy Studio in the Authoring MFE

Scope: `frontend-app-authoring` (branch `kdmccormick/legacy-studio-cleanup`, HEAD `f2dab4ea`), checked
against `openedx-platform` (HEAD `2f56e780d2f`). Paths starting `src/`, `plugins/`, `README.rst`, `.env*`
are in the MFE; paths starting `cms/`, `xmodule/`, `openedx/`, `lms/` are in the platform.
Nothing was built or run; everything below is from reading code and `rg`.

## Summary

* **The "use new X page" waffle fallbacks are already gone from the MFE.** `waffleFlagDefaults`
  (`src/data/api.ts:78-87`) reads only 8 flags, none of which is a hard-coded-True "use_new_*_page"
  field. So all 15 hard-coded `return True` fields in
  `cms/djangoapps/contentstore/rest_api/v1/serializers/course_waffle_flags.py` have **zero MFE
  consumers** and can be deleted from the backend without touching the MFE.
* **What is left is config-flag fallbacks and dangling links.** Three env flags still exist only as
  legacy fallbacks (`ENABLE_UNIT_PAGE`, `ENABLE_ASSETS_PAGE`, `ENABLE_NEW_VIDEO_UPLOAD_PAGE`), and
  about 20 places in the MFE still link or redirect to `STUDIO_BASE_URL/course/...`,
  `/container/...`, `/assets/...` or `/settings/advanced/...`. Every one of those Studio routes now
  just 302s back to the MFE, so each is a wasted cross-origin round trip and should become an
  internal route.
* **The standalone editor page is probably dead.** `/course/:courseId/editor/:blockType/:blockId`
  and `/course/:courseId/editor/course-videos/:blockId` were where legacy Studio's unit page sent the
  browser (`window.location.href = authoring_MFE_base_url + ...`). The only platform code that builds
  those URLs is in non-embed branches of `cms/static/js/views/pages/container.js`, which can no longer
  run. The `returnUrl` machinery in `src/editors` (return to `STUDIO/container/<unit>#<block>`) goes
  with it.
* **Three MFE routes existed only to be iframed by legacy Studio pages** and are now unreachable from
  the platform: `/legacy/preview-changes/:usageKey`, `/component-picker` (+ `/multiple`), and
  `/tagging/components/widget/:contentId`. Each has a matching dead `window.parent.postMessage`.
* **The iframe protocol is mostly healthy, with a small dead fringe.** 40 MFE message types; I found
  four dead or one-sided ones (`refreshIframe`, `xblock-scroll` reply path, `hideXBlockEditorModal`,
  `hashName`/`offset`) plus one unused constant (`plugin.modal`).
* **Two real "legacy editor" flags survive and need a decision**: `useNewPdfEditor`
  (`legacy_studio.pdf_editor`) and `useNewVideoUploadsPage`. Neither falls back to a removed page, so
  neither is dead by decree.
* **README still documents nine `legacy_studio.*` waffle flags**, of which only `exam_settings` (and
  the undocumented `pdf_editor`, `course_outline`) still exist in the platform.
* Rough size of confidently dead MFE code: about 450 lines of source plus about 350 lines of tests,
  and about 20 dangling-link call sites to repoint. The standalone editor route adds roughly 300 more
  if confirmed.

## Findings

### 1. Waffle flags

Store and hook: `getWaffleFlags()` / `waffleFlagDefaults` in `src/data/api.ts:56-110`,
`useWaffleFlags()` in `src/data/apiHooks.ts:58-82`, test helper `mockWaffleFlags()` in
`src/data/apiHooks.mock.ts:12-20`, default axios mock in `src/testUtils.tsx:189-196`.
Endpoint: `GET /api/contentstore/v1/course_waffle_flags[/<course>]`
(`cms/djangoapps/contentstore/rest_api/v1/urls.py:143`).

Flags the MFE reads (all eight keys of `waffleFlagDefaults`):

| Flag | Consumers | Branches | Backend value | Verdict |
|---|---|---|---|---|
| `useNewVideoUploadsPage` | `src/header/hooks.tsx:67` (show "Video Uploads" menu link); `src/editors/containers/VideoEditor/components/VideoEditorModal.tsx:45` then `VideoSettingsModal/index.tsx:34` (show "Replace video" back link) | true: link shown. false: link hidden. No legacy target in either branch | Real `CourseWaffleFlag`, `serializers/course_waffle_flags.py:137-147`, `toggles.py:162-182` | NEEDS DECISION (see below) |
| `useNewPdfEditor` | `src/editors/hasBuiltInEditor.ts:11-13,30`, called from `src/course-unit/xblock-container-iframe/hooks/useMessageHandlers.tsx:61`, `src/course-unit/add-component/AddComponent.tsx:198`, `src/course-unit/unit-sidebar/AddSidebar.tsx:168` | true: React `PdfEditor`. false: block's own `studio_view` in the iframe edit modal (kept path) | `not LEGACY_STUDIO_PDF_EDITOR.is_enabled()`, serializer `:131-135`, `toggles.py:89-103` | NEEDS DECISION |
| `useReactMarkdownEditor` | `src/editors/EditorContext.tsx:41` | Feature flag, no legacy page | Real flag, serializer `:208-213` | MUST STAY (not legacy) |
| `useVideoGalleryFlow` | `src/course-unit/xblock-container-iframe/index.tsx:81,125`; `AddComponent.tsx:108`; `AddSidebar.tsx:56` | Feature flag | Real flag, serializer `:215-219` | MUST STAY (not legacy) |
| `enableCourseOptimizer` | `src/header/hooks.tsx:186` | Feature flag | serializer `:201-206` | MUST STAY |
| `enableCourseOptimizerCheckPrevRunLinks` | `src/optimizer-page/scan-results/ScanResults.tsx:100,667,829,896` | Feature flag | serializer `:221-226` | MUST STAY |
| `enableAuthzCourseAuthoring` | `src/authz/hooks.ts:46`, `src/studio-home/StudioHome.tsx:54`, `src/taxonomy/competency-management/data/apiHooks.ts:161` | Feature flag | serializer `:228-233` | MUST STAY |
| `enableNotifications` | none (searched `enableNotifications` in `src`, `plugins`: only the default at `src/data/api.ts:80`) | n/a | Not in the serializer at all | DEAD (1 line; unrelated to legacy Studio) |

Backend fields with no MFE reader. I searched the MFE for `useNew\w+`, `use_new_\w+` across `src`,
`plugins`, `docs`, `README.rst`, `.env*`; the only hits are the two flags above.

* `use_new_home_page`, `use_new_custom_pages`, `use_new_schedule_details_page`,
  `use_new_advanced_settings_page`, `use_new_grading_page`, `use_new_updates_page`,
  `use_new_import_page`, `use_new_export_page`, `use_new_files_uploads_page`,
  `use_new_course_outline_page`, `use_new_unit_page`, `use_new_course_team_page`,
  `use_new_certificates_page`, `use_new_textbooks_page`, `use_new_group_configurations_page`
  (serializer lines 15-31 and 44-199, all `return True`). **DEAD** as far as this MFE goes. Unchecked:
  other clients of the endpoint (other MFEs, plugins). The example response in
  `views/course_waffle_flags.py` docstring goes with them.

Related leftover: `src/header/Header.tsx:107-108` passes `isNewHomePage={true}` to `StudioHeader`
with a TODO pointing at frontend-app-authoring#3086. DEAD once `frontend-component-header` drops the
prop (other repo).

### 2. Config values and env vars that existed only for legacy fallbacks

Config merge: `src/index.jsx:170-201`. Env files: `.env`, `.env.development`, `.env.test`.

| Key | Consumers | Verdict |
|---|---|---|
| `ENABLE_UNIT_PAGE` | None. Merged at `src/index.jsx:187`; set in `.env:34`, `.env.development:36`, `.env.test:32`. `rg ENABLE_UNIT_PAGE\b` finds no reader in `src` or `plugins` | DEAD (4 lines) |
| `ENABLE_ASSETS_PAGE` | `src/course-outline/page-alerts/PageAlerts.jsx:64-69` only. false branch returns `STUDIO/assets/<course>`, which redirects to the MFE (`cms/djangoapps/contentstore/asset_storage_handlers.py:226`). Default is `'false'` (`src/index.jsx:188`), so the dangling branch is the one in use everywhere. Tests assert the dangling URL: `PageAlerts.test.jsx:220,234` | DEAD (flag + false branch). Replace with `/course/<id>/assets` |
| `ENABLE_NEW_VIDEO_UPLOAD_PAGE` | None. Only `.env.development:42`; not even merged in `src/index.jsx` | DEAD (1 line) |
| `ENABLE_CERTIFICATE_PAGE` | `src/header/hooks.tsx:141`, `src/CourseAuthoringRoutes.tsx:75,187`. Default `'true'`. With `'false'` the menu link and route vanish; Studio's `certificates_list_handler` redirects HTML requests to the MFE (`cms/djangoapps/contentstore/views/certificates.py:143-144`), so there is nothing to fall back to | PROBABLY DEAD as a flag (make unconditional). Unchecked: whether any operator sets it false to hide certificates on purpose |
| `ENABLE_VIDEO_UPLOAD_PAGE_LINK_IN_CONTENT_DROPDOWN` | `src/header/hooks.tsx:67`, `src/CourseAuthoringRoutes.tsx:74,106`. Gates the `/videos` route itself, not just the link | NEEDS DECISION (see below) |
| `ENABLE_ACCESSIBILITY_PAGE` | `src/index.jsx:106`. Default `'false'`. Studio's `/accessibility` redirects to the MFE (`cms/djangoapps/contentstore/views/public.py:62-70`) | NEEDS DECISION (minor; not a legacy fallback, but default-off route with a backend redirect into it) |
| `ENABLE_TEAM_TYPE_SETTING` | None in `src` or `plugins` (merged at `src/index.jsx:178`, `src/setupTest.js:46`) | DEAD, but unrelated to legacy Studio |
| `ENABLE_GRADING_METHOD_IN_PROBLEMS` | None (only `src/index.jsx:196`) | DEAD, unrelated to legacy Studio |
| `ENABLE_UNIT_PAGE_NEW_DESIGN` | `src/course-unit/utils.ts:49-51` and 7 callers | Not legacy Studio. Chooses between two MFE designs; the old one is `src/course-unit/legacy-sidebar/` (15 files, about 1,000 lines). Breadcrumb only |
| `ENABLE_TAGGING_TAXONOMY_PAGES`, `ENABLE_CHECKLIST_QUALITY`, `ENABLE_COURSE_IMPORT_IN_LIBRARY`, `ENABLE_PROGRESS_GRAPH_SETTINGS` | Live feature flags | MUST STAY (not legacy) |

Helper that is now a constant: `getPagePath(courseId, isMfePageEnabled, urlParameter)` in
`src/utils.tsx:125-133`. All three callers pass a literal: `'true'` at `src/header/hooks.tsx:55` and
`src/custom-pages/CustomPages.tsx:130`, `'false'` at
`src/schedule-and-details/requirements-section/entrance-exam/index.jsx:21-25`. The `'false'` branch
(`src/utils.tsx:132`) builds `STUDIO/course/<id>`. **DEAD**: the parameter, the Studio branch, and the
tests at `src/utils.test.tsx:161-180`. The entrance-exam caller should use `/course/<id>`.

### 3. Links and redirects to legacy Studio URLs

I grepped `STUDIO_BASE_URL|getStudioBaseUrl|getApiBaseUrl|studioBaseUrl` (200 non-test hits) and read
every hit that was not an `/api/...` call, plus `window.location` assignments and `returnUrl`.

What each Studio route returns now (`cms/urls.py`):

* `/course/<key>` (`:118`): JSON for `Accept: application/json`; HTML GET goes to `course_index`, a
  redirect to the MFE outline (`views/course.py:346-350,798-805`).
* `/container/<usage_key>` (`:129`): HTML only, redirects to the MFE unit page
  (`views/component.py:136-163`).
* `/assets/<key>/` (`:135`): JSON API; HTML redirects to MFE (`asset_storage_handlers.py:226`).
* `/settings/advanced/<key>` (`:172`): JSON API; HTML GET redirects (`views/course.py:1537-1538`).
* `/library/<library-v1 key>` (`:242`): still renders Django `library.html`
  (`views/library.py:273-303`). Library pass territory.
* `/course_rerun/<key>` (`:127`): still renders Django `course-create-rerun.html`
  (`views/course.py:360-374`). Not linked from the MFE (see below).
* `/export_git/<key>` (`:248`): Django `export_git.html`. **The MFE has no link to it at all**
  (`rg export_git src plugins` is empty).

Dangling (target only redirects back to the MFE):

| MFE site | Target | Fix |
|---|---|---|
| `src/export-page/export-modal-error/ExportModalError.tsx:30-32` (`window.location.assign`) | `STUDIO/course/<id>` | `navigate('/course/<id>')` |
| `src/export-page/export-modal-error/ExportModalError.tsx:27-29` | `errorUnitUrl`, from backend `edit_unit_url` = `reverse_usage_url("container_handler", ...)` (`cms/djangoapps/contentstore/tasks.py:424`). A relative `/container/...` path assigned on the MFE origin, so it resolves against the MFE host, not Studio | Likely a bug today; build `/course/<id>/container/<key>` |
| `src/import-page/import-stepper/ImportStepper.tsx:24-25` (`window.location.replace`) | `STUDIO/course/<id>` | internal route |
| `src/header/hooks.tsx:152,176` | `STUDIO/course/<id>#export-tags` | `/course/<id>#export-tags` (handled at `src/course-outline/CourseOutline.tsx:166-177`) |
| `src/course-libraries/ReviewTabContent.tsx:76` | `STUDIO/container/<key>` | internal route |
| `src/course-libraries/ReviewTabContent.tsx:80` | `STUDIO/course/<ctx>?show=<key>` | internal route |
| `src/library-authoring/component-info/ComponentUsage.tsx:29-31,74` | `STUDIO/container/<key>` (tests: `ComponentDetails.test.tsx:94-104`) | internal route |
| `src/group-configurations/utils.js:10`, used by `common/UsageList.jsx:40` | `STUDIO` + backend `usage[].url` = `/container/...` (`cms/djangoapps/contentstore/course_group_config.py:147-152`) | internal route |
| `src/group-configurations/experiment-configurations-section/ExperimentCard.tsx:59-62` | `STUDIO/course/<id>` | internal route |
| `src/group-configurations/content-groups-section/ContentGroupCard.tsx:53-56` | `STUDIO/course/<id>` | internal route |
| `src/files-and-videos/generic/UsageMetricsMessage.jsx:29`, `DeleteConfirmationModal.jsx:55` | `STUDIO` + backend `usage_locations[].url` = `/container/<unit>#<block>` (`asset_storage_handlers.py:199,215`) | internal route |
| `src/course-outline/page-alerts/PageAlerts.jsx:64-69` | `STUDIO/assets/<id>` (see `ENABLE_ASSETS_PAGE`) | internal route |
| `src/course-outline/page-alerts/PageAlerts.jsx:173,241` | `STUDIO` + `advance_settings_url` = `/settings/advanced/<id>` (`cms/djangoapps/contentstore/utils.py:1941`, `views/course.py:777`) | `/course/<id>/settings/advanced` |
| `src/course-unit/clipboard/paste-notification/components/ActionButton.jsx:9` | `STUDIO/assets/<id>/`, passed as `to=` of a react-router `Link`, which treats it as a path | internal route (also a latent bug) |
| `src/generic/course-upload-image/index.jsx:36,95` | `STUDIO/assets/<id>` | internal route |
| `src/data/services/StudioApiService.js:27-29`, used by `plugins/course-apps/proctoring/Settings.jsx:422` | `STUDIO/course/<id>` | internal route |
| `src/schedule-and-details/requirements-section/entrance-exam/index.jsx:21-25` | `STUDIO/course/<id>` via `getPagePath(..., 'false', 'course')` | internal route |
| `src/editors/data/services/cms/urls.ts:14-16,18-45` (`unit`, `returnUrl`), `src/editors/sharedComponents/ErrorBoundary/ErrorPage.jsx:28-29` | `STUDIO/container/<unit>#<block>`, `STUDIO/course/<id>` | see "standalone editor" below |

Studio-home course cards: `src/studio-home/card-item/index.tsx:236-241,277-281` still carries a
`url` prop documented as "If we might be redirecting to the legacy Studio view". For courses,
`url` is `/course/<key>` from the backend (`views/course.py:1038`) and is used as-is as an in-MFE
path (`courses-tab/index.tsx:104`), so it works, but the comment and the `path | url` union are
leftovers. For V1 libraries (`libraries-tab/index.tsx:74`) `url` is resolved against `STUDIO_BASE_URL`
and points at the Django `library.html` page: library pass.

Fine (API call, asset URL, or kept iframe), spot-checked: `getIframeUrl` and `getLegacyEditModalUrl`
(`src/course-unit/xblock-container-iframe/utils.ts:28,39`); `LibraryBlock.tsx:71`
(`/xblocks/v2/<key>/embed/<view>/`); `getLibraryV1ExportUrl` (`src/studio-home/data/api.ts:81`, kept
by decree); `export`/`export_status`/`import`/`import_status` JSON calls; `/xblock/...` JSON;
`/assets/<id>/` JSON; `/videos/`, `/video_images/`, `/transcript_*`; `/course_team/` JSON;
`/textbooks/`, `/group_configurations/`, `/certificates/` JSON; `/course_info_update/`;
`request_course_creator`; `organizations`; signature and thumbnail image URLs; `library_assets/`
static roots; `src/generic/studio-login-redirect/` (Studio session and login);
`CardHeader.tsx:135-138` (`proctoringExamConfigurationLink`, an LMS instructor-dashboard URL);
`mfeProctoredExamSettingsUrl` (already an MFE-relative path, `utils.py:256-265`);
`rerunLink` (`card-item/index.tsx:175` uses it as an in-MFE `Link` to the MFE's own
`/course_rerun/:courseId` route, `src/index.jsx:105`).

### 4. Dead components and code paths

**4a. Standalone editor page (entered only from legacy Studio). PROBABLY DEAD.**

* Routes `editor/course-videos/:blockId` and `editor/:blockType/:blockId?`
  (`src/CourseAuthoringRoutes.tsx:135-142`), `src/editors/EditorContainer.tsx` (90 lines) and test
  (99), `src/selectors/VideoSelectorContainer.tsx` (21) and test (19), the `isEditor` header/footer
  suppression in `src/CourseAuthoringPage.tsx:32-47` ("temporarily served from their own pages ...
  TNL-9591"), and the stale `LegacyProctoringRoute` comment at `src/CourseAuthoringRoutes.tsx:61-64`.
* Evidence: in-MFE editing always goes through `EditorPage` in a modal with a `returnFunction`
  (`xblock-container-iframe/index.tsx:315-326`, `AddComponent.tsx:361-374`, `AddSidebar.tsx:276-289`,
  `library-authoring/components/ComponentEditorModal.tsx:42`). `rg "editor/"` outside `src/editors`
  finds only the route definitions. The platform builds these URLs only at
  `cms/static/js/views/pages/container.js:545-575` and `:1226-1233`, both after an
  `if (this.options.isIframeEmbed) return postMessage(...)`; the container page is now only ever
  created with `isIframeEmbed: true` (`cms/templates/container_chromeless.html:196`).
* Goes with it: `returnUrl` and `unit`/`libraryV1` URL builders (`src/editors/data/services/cms/urls.ts:10-45`),
  selector `src/editors/data/redux/app/selectors.ts:31-45`, the `destination: returnFunction ? '' : returnUrl`
  fallbacks (`src/editors/containers/EditorContainer/hooks.ts:31-34,78-82`,
  `ProblemEditor/components/EditProblemView/index.jsx:43,101`, `GamesEditor/GamesEditor.tsx:68,138`,
  `VideoGallery/hooks.js:142,152-170`, `VideoEditorModal.tsx:27`, `VideoUploadEditor/hooks.js:22`),
  and the "return to unit/outline" buttons in `ErrorBoundary/ErrorPage.jsx:27-53`.
* Unchecked: whether anything outside these two repos deep-links to `/course/<id>/editor/...`
  (the platform attribute `authoring_MFE_base_url` at `cms/templates/studio_xblock_wrapper.html:87`
  and `get_editor_page_base_url`, `utils.py:268-277`, are the only producers I found). The
  `returnUrl` for V1 libraries (`STUDIO/library/<key>`) is a library-pass item.

**4b. MFE routes that were iframed by legacy Studio pages.**

* `/legacy/preview-changes/:usageKey` (`src/index.jsx:103`),
  `src/library-authoring/legacy-integration/PreviewChangesEmbed.tsx` (47) and test (53), export at
  `src/library-authoring/index.tsx:5`, and the message noted as legacy-only at
  `src/library-authoring/component-comparison/messages.ts:15`. Only platform user:
  `cms/static/js/views/modals/preview_v2_library_changes.js:68`, reached from
  `container.js:634-640` after the `isIframeEmbed` early return at `:613-628`. **DEAD** (with that
  platform modal).
* `/component-picker` and `/component-picker/multiple` (`src/index.jsx:85-102`) and the default
  callbacks `defaultComponentSelectedCallback` / `defaultSelectionChangedCallback`
  (`src/library-authoring/component-picker/ComponentPicker.tsx:45-54`, commented "Used by the legacy
  UI"), which post `pickerComponentSelected` / `pickerSelectionChanged` to `window.parent`. Platform
  users: `cms/djangoapps/contentstore/utils.py:419`, `container.js:653`,
  `cms/static/js/views/components/add_library_content.js`, `.../modals/select_v2_library_content.js`;
  each is behind an `isIframeEmbed` early return (`add_xblock.js:103-110`,
  `select_v2_library_content.js:83-91`). The MFE uses `LibraryAndComponentPicker` directly with
  explicit callbacks (`AddComponent.tsx:341`). **PROBABLY DEAD**; unchecked: the test file
  `ComponentPicker.test.tsx:119-271` leans on the default callbacks and would need rewriting, and the
  platform's non-embed modals must go at the same time.
* `/tagging/components/widget/:contentId` (`src/index.jsx:118-121`) and the `variant === 'drawer'`
  with no `onClose` branch that posts `'closeManageTagsDrawer'`
  (`src/content-tags-drawer/ContentTagsDrawer.tsx:273-279`; tests `ContentTagsDrawer.test.tsx:571-640`).
  Platform builds the URL in `get_taxonomy_tags_widget_url` (`utils.py:514-531`) and iframes it via
  `TaggingDrawerUtils.openDrawer` (`cms/static/js/views/utils/tagging_drawer_utils.js:24-44`), which
  needs a `#manage-tags-drawer` element. No remaining template has one (`rg manage-tags-drawer cms
  common/static` hits only that JS file's comment and `_drawer.scss`), so `openDrawer` is a no-op.
  **PROBABLY DEAD**; unchecked: nothing else iframes the widget URL.

**4c. Flag-fallback remnants** (covered above): `getPagePath` Studio branch, `ENABLE_ASSETS_PAGE`
branch, `StudioApiService.getStudioCourseRunUrl`, `CardItem` `url` prop doc.

**4d. `legacyLink` in Pages & Resources.** `src/pages-and-resources/pages/PageSettingButton.jsx:17,25-29`
decides "link to custom-pages/textbooks" by substring-matching the backend's `legacy_link`
(`openedx/core/djangoapps/course_apps/rest_api/v1/views.py:67,86-88`,
`lms/djangoapps/courseware/plugins.py:167,313`). The link itself is never followed. Not dead, but the
MFE should key off the app `id` and the backend field can then go. **NEEDS DECISION** (small; touches
the course-apps API). Test: `PageSettingButton.test.jsx`, `PageCard.test.jsx:21-26,63`.

**4e. Editor paths: legacy (iframe) versus React.**

* Decision point: `hasBuiltInEditor()` (`src/editors/hasBuiltInEditor.ts:22-31`) over
  `supportedEditors` (`src/editors/supportedEditors.ts:12-20`): `html`, `video`, `problem`,
  `video_upload`, `pdf` (unless `useNewPdfEditor` is false), `games`.
* Everything else opens the iframe edit modal: `ModalIframe` (`src/generic/modal-iframe/`, 43 lines)
  with `src = STUDIO/xblock/<key>/action/edit` (`xblock-container-iframe/index.tsx:95,196-204,279-284`,
  `utils.ts:37-39`). That covers all advanced/third-party XBlocks, `split_test`, `library_content`,
  `itembank`, `openassessment`, `lti_consumer`, `drag-and-drop-v2`, `discussion`, `poll`, etc., and
  the unit-level "Edit" header button for container-type pages (`src/course-unit/hooks.tsx:99-101`,
  which posts `editXBlock` to its own window). **MUST STAY.**
* For V2 library blocks with no React editor the MFE uses a different iframe:
  `src/editors/AdvancedEditor.tsx` renders `LibraryBlock view="studio_view"` against
  `/xblocks/v2/<key>/embed/studio_view/` and listens for `xblock-event` (`:38-62`). **MUST STAY**,
  not part of the `cms/static` path.

### 5. The iframe integration (kept) and its postMessage protocol

Embeds:

* Unit iframe: `<iframe name="xblock-iframe" src=STUDIO/container_embed/<key>>` in
  `src/course-unit/xblock-container-iframe/index.tsx:339-354`; URL from `utils.ts:28`. Platform:
  `container_embed_handler` renders `container_chromeless.html` (`views/component.py:171-196`).
* Edit modal iframe: `ModalIframe` as above. Platform: `xblock_edit_view` renders
  `container_editor.html` (`views/block.py:365-397`), which runs `EditXBlockModal`
  (`cms/templates/container_editor.html:113-126`).
* Plumbing: `IframeProvider` / `sendMessageToIframe` (`src/generic/hooks/context/iFrameContext.tsx`,
  posts `{type, payload}`), `useIframeMessages`
  (`src/generic/hooks/useIframeMessages.tsx`, dispatches by `type`),
  `useIframeBehavior` (`src/generic/hooks/useIframeBehavior.tsx`).
  Type names: `messageTypes` in `src/course-unit/constants.ts:45-85`, `iframeMessageTypes` in
  `src/constants.ts:108-114`.
* Side channel: `BroadcastChannel('studio_clipboard_channel')` shared by the MFE
  (`src/constants.ts:69`, `src/generic/clipboard/hooks/useClipboard.ts:70,92`) and the iframe
  (`container.js:92,337,821,832`). A BroadcastChannel is same-origin, so when the MFE and Studio are
  on different origins these are two separate channels that happen to share a name: MFE tabs talk to
  MFE tabs, embedded Studio iframes talk to each other. Kept as is.

MFE to iframe (sender, then platform handler in `cms/static/js/views/pages/container.js`):

| Type | MFE sender | Platform handler |
|---|---|---|
| `refreshXBlock` | `xblock-container-iframe/index.tsx:118`, `AddComponent.tsx:133`, `AddSidebar.tsx:112`, `PublishControls.tsx:69`, `ComponentInfoSidebar.tsx:87`, `UnitInfoSidebar.tsx:98` | `:152` |
| `completeXBlockEditing` | `index.tsx:207`, `preview-changes/index.tsx:340` | `:155` |
| `completeManageXBlockAccess` | `index.tsx:182`, `header-title/HeaderTitle.tsx:68` | `:158` |
| `completeXBlockDuplicating` | `course-unit/hooks.tsx:143`, `ComponentInfoSidebar.tsx:99` | `:161`, `:1067` |
| `completeXBlockMoving` | `move-modal/hooks.tsx:200` | `:164` |
| `rollbackMovedXBlock` | `course-unit/hooks.tsx:173` | `:167` |
| `addXBlock` | `course-unit/data/thunk.js:124` | `:170`, `:1013` |
| `completeXBlockDeleting` | `course-unit/data/thunk.js:172` | `:1096` |
| `clearSelection` | `unit-sidebar/UnitSidebarContext.tsx:79` | `:179` |
| `selectXBlock` | `index.tsx:224` | `:182` |
| `addSelectedComponentsToBank` | `AddComponent.tsx:126` | `modals/select_v2_library_content.js:41` |
| `authoring.events.tags.updated`, `authoring.events.tags.count.updated` | `src/content-tags-drawer/data/apiHooks.ts:216-241` (to the unit iframe and to `window.top`, target origin `STUDIO_BASE_URL`) | `cms/static/js/views/tag_count.js:19-36` (live in the embed via `studio_xblock_wrapper.html:52-58`); `container_subviews.js:374-391` |

Iframe to MFE (platform sender, then MFE handler):

| Type | Platform sender | MFE handler |
|---|---|---|
| `plugin.resize` | `cms/templates/container_chromeless.html:237-245` | `useIframeBehavior.tsx:59`, `course-unit/hooks.tsx:346` |
| `plugin.videoFullScreen` | video block JS (`xmodule/assets/video/public/js/04_video_full_screen.js:167`, also xblocks-core) | `useIframeBehavior.tsx:66` |
| `toggleCourseXBlockDropdown` | `container.js:518,714,745,868,918,948`, `cms/static/js/base.js:80` | `useMessageHandlers.tsx:52` |
| `manageXBlockAccess` | `container.js:525` | `:50` |
| `newXBlockEditor` | `container.js:555` (html, video, problem, pdf) | `:48` |
| `editXBlock` | `container.js:579` | `:59-66` (re-checks `hasBuiltInEditor`) |
| `showXBlockLibraryChangesPreview` | `container.js:616` | `preview-changes/index.tsx:321` |
| `copyXBlock` / `copyXBlockLegacy` | `container.js:795` (the latter on split_test pages) | `:45`, `:75` |
| `duplicateXBlock`, `deleteXBlock`, `unlinkXBlock` | `container.js:861,941,968` | `:49,46,47` |
| `showMoveXBlockModal` | `container.js:902` (also self-dispatched by `src/course-unit/iframeEvents.ts:12-27`) | `move-modal/hooks.tsx:67` |
| `scrollToXBlock` | `container.js:278,1060` | `:51` |
| `xblockSelected` | `container.js:501` | `:85` |
| `openManageTags` | `container.js:773` | `:72` |
| `pasteComponent`, `addNewComponent`, `hideProcessingNotification` | `container.js:386,1019,207/1033` | `:74,73,79` |
| `handleViewXBlockContent`, `handleViewGroupConfigurations` | `container.js:1156` | `course-unit/hooks.tsx:190,195` |
| `handleRedirectToXBlockEditPage` | `container.js:1216` | `:80` |
| `refreshPositions` | `cms/static/js/views/container.js:132` | `:70` |
| `showComponentTemplates`, `showSingleComponentPicker` | `components/add_xblock.js:58,106` | `course-unit/hooks.tsx:201`, `AddComponent.tsx:117` |
| `showMultipleComponentPicker` | `modals/select_v2_library_content.js:86` | `AddComponent.tsx:114` |
| `studioAjaxError` | `cms/static/cms/js/main.js:53` | `:69` |
| `saveEditedXBlockData` | `modals/edit_xblock.js:231` (edit modal iframe) | `:68` |
| `closeXBlockEditorModal` | `modals/edit_xblock.js:252`, `modals/base_modal.js:149` | `:67` |

One-sided or dead message types:

| Type | State | Verdict |
|---|---|---|
| `refreshIframe` | MFE handles it (`useMessageHandlers.tsx:71`, `index.tsx:243-247`). Only sender is the legacy Randomized Content Block's "Update now" JS, `xmodule/assets/library_content/public/js/library_content_edit.js:22-36`. Not sent from `cms/static` or xblocks-core | PROBABLY DEAD with the legacy library "update now" (decree item 3); library pass to confirm |
| `scrollToXBlock` as an inbound case on the platform (`container.js:173-178`) and its reply `xblock-scroll` | The MFE never sends `scrollToXBlock` to the iframe (it only receives it). So the platform case never runs, `xblock-scroll` is never sent, and the MFE handler `useIframeBehavior.tsx:86-95` plus `iframeMessageTypes.xblockScroll` and test `src/generic/hooks/tests/hooks.test.tsx:132-160` are unreachable | DEAD on both sides |
| `hideXBlockEditorModal` | Sent by `modals/base_modal.js:122-128`; no MFE handler (`rg hideXBlockEditorModal src` is empty) | DEAD sender (platform) |
| `{hashName}` in, `{offset}` out | Platform listens for `hashName` and replies `{offset}` (`container_chromeless.html:227-235`); the MFE never sends `hashName` (`rg hashName src` is empty). The MFE's `default:` branch for `data.offset` (`useIframeBehavior.tsx:96-102`) looks up `document.getElementById('unit-iframe')`, an id that does not exist in the MFE, so it would throw if it ever ran | DEAD on both sides (copied from the Learning MFE) |
| `plugin.modal` | Constant only (`src/constants.ts:109`); no reader | DEAD (1 line) |
| `closeManageTagsDrawer`, `pickerComponentSelected`, `pickerSelectionChanged` | MFE posts to `window.parent`; the platform listeners are in non-embed code only | PROBABLY DEAD, see 4b |
| `window.top?.postMessage(...)` copy of the two tags events | `content-tags-drawer/data/apiHooks.ts:225,241` and the comment at `:205-210` ("temporary feature to support the legacy Django template courseware page"). In the MFE `window.top` is the MFE itself and the target origin is Studio, so the browser drops it | DEAD (the `unitIframe?.postMessage` half stays) |
| `newXBlockEditor` | Live, but redundant: the MFE's `editXBlock` handler already routes to the React editor when `hasBuiltInEditor` says so (comment at `useMessageHandlers.tsx:55-58`) | Breadcrumb: the platform could always send `editXBlock` and drop its hard-coded block-type list |
| `openManageTags` | Live, but after posting, the platform falls through and also calls the no-op `TaggingDrawerUtils.openDrawer` (`container.js:770-781`) | Breadcrumb |

### 6. README, docs and env that still document legacy flags

* `README.rst:12`: "A few parts of Studio still default to the 'legacy' pages defined in
  edx-platform ...". Stale. **DEAD text.**
* `README.rst:351-363`, section "Legacy Studio": lists `legacy_studio.text_editor`, `video_editor`,
  `problem_editor`, `advanced_settings`, `updates`, `export`, `import`, `files_uploads`,
  `exam_settings`. Of these only `legacy_studio.exam_settings` still exists in the platform
  (`cms/djangoapps/contentstore/toggles.py:70-79`); the rest are gone (`rg "legacy_studio\.\w+"` over
  platform `*.py` finds only `course_outline`, `exam_settings`, `pdf_editor`). **DEAD text**, except
  the exam-settings line, which waits on the backend pass.
* `README.rst:160-161`: tells the reader to visit `localhost:18010/textbooks/...` and `.../tabs/...`
  "in Studio"; both now redirect to the MFE. Stale.
* `README.rst:222-234` ("Advanced Settings", "Files & Uploads": "will now be served by this frontend,
  instead of the UI built into edx-platform ... for each enabled course"). Stale wording.
* `README.rst:254-256`: requires waffle flag `new_studio_mfe.use_tagging_taxonomy_list_page`. That
  flag no longer exists in the platform (same `rg`). **DEAD text.**
* `README.rst:119-121`: `discussions.pages_and_resources_mfe` still exists in the platform (4 hits).
  Not legacy Studio; left alone.
* `README.rst:276-279`: `disable_legacy_libraries` / `disable_new_libraries`. Library pass.
* `.env`, `.env.development`, `.env.test`: `ENABLE_UNIT_PAGE`, `ENABLE_ASSETS_PAGE`; and
  `.env.development:42` `ENABLE_NEW_VIDEO_UPLOAD_PAGE`. DEAD, see section 2.
* `docs/` (2 ADRs, 2 how-tos) has no legacy or waffle mentions (`rg -i "legacy|waffle" docs` is empty).
* Code comments: `src/data/api.ts:72-77` (waffle defaults "may drift", issue #2094) is still accurate.

## Must stay

* `src/course-unit/xblock-container-iframe/` (about 600 lines): the unit iframe, the edit modal
  iframe, and the message handlers. Brief item 1.
* `src/generic/modal-iframe/`, `src/generic/hooks/` (`useIframeBehavior`, `useIframeMessages`,
  `useIframeContent`, `iFrameContext`), `messageTypes` (`src/course-unit/constants.ts:45-85`).
* `hasBuiltInEditor` / `supportedEditors` and the fallback to `/xblock/<key>/action/edit` for every
  block type without a React editor.
* `src/editors/AdvancedEditor.tsx` and `src/library-authoring/LibraryBlock/` (V2 library iframe
  path, separate from `cms/static`).
* `useWaffleFlags` itself and the five real feature flags.
* The tags-count postMessage to the unit iframe (`content-tags-drawer/data/apiHooks.ts:216-241`,
  `unitIframe` half), because the embed's per-block tag counts listen for it.
* Legacy libraries list, Migrate and Export on the home page (`src/studio-home/tabs-section/libraries-tab/`,
  `getLibraryV1ExportUrl`, `src/legacy-libraries-migration/`). Brief item 3.
* All JSON calls to non-`/api/` Studio routes listed under "Fine" in section 3.

## Needs a decision

* **`useNewPdfEditor` / `legacy_studio.pdf_editor`.** A live opt-out that sends PDF blocks to their
  own `studio_view` in the kept iframe modal. Not a removed page, so not dead by decree, but it is
  the last `legacy_studio.*` editor flag. Removing it would delete `optOutFlags`
  (`hasBuiltInEditor.ts:4-13,29-30`), the flag in three callers, the `use-new-editor-pdf` attribute
  check in `container.js:539-544`, and the serializer field.
* **`useNewVideoUploadsPage` and `ENABLE_VIDEO_UPLOAD_PAGE_LINK_IN_CONTENT_DROPDOWN`.** Two switches
  for one feature, and they disagree: the menu link shows if either is on (`header/hooks.tsx:67`), but
  the `/videos` route exists only if the env flag is on (`CourseAuthoringRoutes.tsx:74,106`). With the
  waffle flag on and the env flag off, the link leads to a 404. Studio's `/videos/<course>` HTML also
  redirects to that route (`video_storage_handlers.py:808`). Tied to platform#37972 (page needs the
  edX video pipeline). Pick one switch.
* **`ENABLE_CERTIFICATE_PAGE`.** Default on; off just hides a page that has no other home. Probably
  make it unconditional.
* **Git export.** `/export_git/<course>` is still a Django page (`cms/urls.py:246-251`,
  `export_git.html`) and the MFE has no link to it. Either add an MFE page or accept that it is only
  reachable by typing the URL (backend pass owns the page itself).
* **`legacy_link` in the course-apps API** (4d): rename or drop, since the MFE only substring-matches it.
* **Standalone editor routes** (4a): confirm nobody deep-links to `/course/<id>/editor/...` before
  deleting.
* **Hard-coded-True serializer fields**: safe for this MFE; confirm no other client reads them.

## Breadcrumbs

* JS simplification for the kept path: `cms/static/js/views/pages/container.js` has about 30
  `isIframeEmbed` checks, and the factory is only ever called with `isIframeEmbed: true`
  (`container_chromeless.html:196`; `container_editor.html` loads the bundle but only uses
  `EditXBlockModal`). Every `else`/fall-through after those checks is dead: the in-page modals
  (`PreviewLibraryChangesModal`, `AddLibraryContent`, `SelectV2LibraryContent` render path,
  `TaggingDrawerUtils`, move modal, in-page editor redirect at `:545-575` and `:1226-1233`),
  `ViewUtils.setScrollOffset` at `:1235`. The backend pass should own this; listed here because it is
  what makes the MFE routes in 4b dead.
* The protocol could shrink: drop `newXBlockEditor` in favour of `editXBlock`; drop
  `hideXBlockEditorModal`, the inbound `scrollToXBlock` case, and the `hashName`/`offset` listener in
  `container_chromeless.html:221-235`.
* `src/course-unit/legacy-sidebar/` (15 files, about 1,000 lines) and `ENABLE_UNIT_PAGE_NEW_DESIGN`
  are an MFE-internal old design, default off. Not legacy Studio, but a sizeable removal candidate;
  the "legacy manage tags modal" in `xblock-container-iframe/index.tsx:225-229,355-364` goes with it.
* Stale comments to sweep: `src/CourseAuthoringRoutes.tsx:61-64` (`LegacyProctoringRoute`),
  `src/CourseAuthoringPage.tsx:39-43` (TNL-9591), `src/studio-home/card-item/index.tsx:238-241`,
  `src/content-tags-drawer/data/apiHooks.ts:205-210`, `src/content-tags-drawer/common/context.ts:74`.
* Naming: `getLegacyEditModalUrl`, `handleShowLegacyEditXBlockModal`, `legacyEditModalIframeTitle`,
  `copyXBlockLegacy`, and `getLegacyApiUrl` (`src/group-configurations/data/api.ts:18`) all describe
  kept, live paths. Renaming them would stop them being mistaken for dead code.
* Not finished: I did not open every one of the 200 `STUDIO_BASE_URL` hits that contain `/api/`; I
  did not check `plugins/course-apps/*` beyond proctoring, live and xpert_unit_summary; I did not
  verify the hard-coded serializer fields against other MFEs; and my per-constant usage count of
  `messageTypes` was done by reading the grep output, not by a script.
* Other areas I tripped over: Django `course-create-rerun.html` still rendered by
  `course_rerun_handler` (`views/course.py:360-374`) although the MFE has its own
  `/course_rerun/:courseId`; Django `library.html` still served at `/library/<v1 key>` and linked
  from the MFE's legacy libraries tab and from `src/editors` `returnUrl`; platform toggles
  `LEGACY_STUDIO_EXAM_SETTINGS` and `LEGACY_STUDIO_COURSE_OUTLINE` still defined
  (`toggles.py:79,194`).
