# Pass 01: Studio URL routes, Python views, toggles and settings

Repo: `openedx-platform` at `kdmccormick/legacy-studio-cleanup` (2f56e780d2f). MFE: `frontend-app-authoring` at f2dab4ea.
All paths are relative to the platform repo unless prefixed `MFE:`. `C/` is shorthand for `cms/djangoapps/contentstore/`.
Nothing was modified. No tests or builds were run; every claim below comes from reading code and `rg`.

## Summary

* Only **three** non-kept Studio views still render an HTML page: `course_rerun_handler` (`course-create-rerun.html`),
  `library_handler` (`library.html`, legacy library authoring) and `export_git` (`export_git.html`). Everything else
  in `cms/urls.py` is JSON, a redirect to the MFE, or the kept preview/edit path. The first is plainly dead (the MFE has
  its own `/course_rerun/:courseId` page); the second is dead by decree but **the MFE still links to it**; the third has
  no MFE replacement and needs a decision.
* Once those three go, the only users of `base.html` are the error pages, so the course/library navigation in
  `cms/templates/widgets/header.html` (and the URL helpers only it calls: `get_optimizer_url`, `get_course_libraries_url`)
  has no reachable caller. Templates `export.html`, `import.html` are already rendered by nothing.
* The waffle-flags serializer hard-codes **15** `use_new_*` fields to `True`. The MFE reads none of them
  (it reads only 7 live fields). All 15 can be dropped from the serializer without an MFE change.
* Dead toggles: `legacy_studio.course_outline` (no reader at all), `legacy_studio.exam_settings` (reader only chooses
  between an MFE path and `''`; no legacy page left), `contentstore.split_library_on_studio_dashboard` (only feeds a
  `split_studio_home` field the MFE never reads, and a branch that is unreachable), `studio.enable_video_upload_pagination`
  (only feeds an argument that is thrown away).
* Dead settings in `cms/envs/common.py`: `GITHUB_PUSH`, `UPLOAD_CHUNK_SIZE_IN_MB`, `MAX_ASSET_UPLOAD_FILE_SIZE_URL`,
  `REQUIRE_JS` (CMS copy), `ENABLE_LIBRARY_INDEX` (no indexer exists), and the `pipeline_js/templates` Mako dir
  (directory does not exist). `STUDIO_FRONTEND_CONTAINER_URL` is already gone.
* Dead Python with no callers outside tests: three course-listing helpers in `views/course.py` (about 107 lines),
  `get_xblock_aside_instance`, `is_library_content`, and about 15 pass-through wrappers and duplicated constants in
  `views/videos.py` and `views/assets.py`.
* The HTML branches that only redirect cannot simply be deleted: the MFE itself links to Studio `/container/<key>`,
  `/course/<key>?show=`, `/assets/<course>/` and `/settings/advanced/<course>#...` and relies on those redirects.
* `ENABLE_CONTENT_LIBRARIES` is tested in `cms/urls.py:240` as `if toggles.ENABLE_CONTENT_LIBRARIES:`. That is a
  `SettingToggle` object, which is always truthy, so the `library_handler` route is registered unconditionally.

## Findings

### 1. Route table for `cms/urls.py`

Legend for "browser GET": **JSON** = JSON/REST only; **REDIR** = redirect to MFE; **HTML** = Django/Mako page;
**KEPT** = kept preview/edit path; "MFE caller" says whether `frontend-app-authoring/src` (non-test) hits the route.

#### 1a. Routes defined directly in `cms/urls.py`

| Line | Pattern | View | Browser GET | MFE caller |
|---|---|---|---|---|
| 60-65 | `transcripts/{upload,download,check,choose,replace,rename}` | `views/transcripts_ajax.py` | JSON | only `check`, `replace` (`MFE:src/editors/data/services/cms/urls.ts:107,111`) |
| 65 | `preview/xblock/<key>/handler/<h>` | `preview_handler` | KEPT (XBlock handler in preview) | via iframe |
| 67 | `xblock/<key>/handler/<h>` | `component_handler` | KEPT / JSON | yes |
| 69 | `xblock/resource/<type>/<uri>` | `common_views.xblock.xblock_resource` | static asset; SHARED WITH LMS | via iframe |
| 72 | `not_found` | `views/error.py:not_found` | HTML `error.html` | no |
| 73 | `server_error` | `views/error.py:server_error` | HTML `error.html` | no |
| 74 | `organizations` | `OrganizationListView` | JSON | yes (`MFE:src/generic/data/api.ts:15`) |
| 78 | `event` | `views/helpers.py:event` | 204 no-op | no; kept JS posts here (`common/static/js/src/logger.js:13`) |
| 92 | `update_lang/` | lambda | redirect to LMS | no |
| 99-100 | `''`, `howitworks` | `RedirectView` to `/home/` | REDIR (two hops) | no |
| 101 | `signin_redirect_to_lms` | `login_redirect_to_lms` | redirect to LMS login | n/a (`LOGIN_URL`) |
| 102 | `request_course_creator` | `request_course_creator` | JSON (POST) | yes |
| 103 | `course_team/<key>[/<email>]` | `course_team_handler` | REDIR (`views/user.py:56-59`) else JSON | JSON yes (`MFE:src/course-team/data/api.ts:9`) |
| 105 | `course_info/<key>` | `course_info_handler` | REDIR only (`views/course.py:1323`) | no |
| 107 | `course_info_update/<key>/<id>` | `course_info_update_handler` | JSON | yes |
| 110 | `home/` | `course_listing` | REDIR only (`views/course.py:710`) | no |
| 111 | `home_library/` | `library_listing` | REDIR only (`views/course.py:721`) | no |
| 112 | `course/<key>/search_reindex` | `course_search_index_handler` | JSON | yes (`reindexLink`) |
| 116 | `course/<key>` | `course_handler` | REDIR via `course_index` (`views/course.py:346-350,805`); JSON GET outline, POST create/rerun | JSON yes (`MFE:src/generic/data/api.ts:9`); HTML redirect yes (see 1c) |
| 118 | `checklists/<key>` | `checklists_handler` | REDIR only | no (only `widgets/header.html:38`) |
| 122 | `course_notifications/<key>/<id>` | `course_notifications_handler` | JSON; HTML is 404 | yes (dismiss link) |
| 125 | `course_rerun/<key>` | `course_rerun_handler` | **HTML `course-create-rerun.html`** | no (MFE has its own page) |
| 127 | `container/<usage_key>` | `container_handler` | REDIR only (`views/component.py:134-165`) | yes, as a link (see 1c) |
| 129 | `container_embed/<usage_key>` | `container_embed_handler` | **KEPT** HTML `container_chromeless.html` | yes (iframe) |
| 131 | `orphan/<key>` | `orphan_handler` | JSON | no |
| 133 | `assets/<key>/<asset>` | `assets_handler` | REDIR (`asset_storage_handlers.py:226`) else JSON | both |
| 136 | `assets/<key>/<asset>/usage` | `asset_usage_path_handler` | JSON | yes |
| 139 | `import/<key>` | `import_handler` | REDIR (`views/import_export.py:106`) else JSON | JSON yes |
| 141 | `import_status/<key>/<file>` | `import_status_handler` | JSON | yes |
| 148 | `export/<key>` | `export_handler` | REDIR (`views/import_export.py:383`) else JSON/tarball | yes, incl. legacy library export |
| 150,152 | `export_output/`, `export_status/` | export handlers | file / JSON | yes |
| 154 | `xblock/outline/<key>` | `xblock_outline_handler` | JSON; HTML is 404 | yes (`MFE:src/content-tags-drawer/data/api.ts:41`) |
| 156 | `xblock/container/<key>` | `xblock_container_handler` | JSON; HTML is 404 | no; kept JS `cms/static/js/models/xblock_container_info.js:5` |
| 158 | `xblock/<key>/action/edit` | `xblock_edit_view` | **KEPT** HTML `container_editor.html` | yes (iframe) |
| 160 | `xblock/<key>/<view_name>` | `xblock_view_handler` | **KEPT** JSON carrying HTML; non-JSON is 406 | yes |
| 162 | `xblock/<key>` | `xblock_handler` | JSON; non-JSON is 406 | yes |
| 164 | `tabs/<key>` | `tabs_handler` | REDIR (`views/tabs.py:67`); JSON POST reorder | redirect only, via course-app `legacyLink` |
| 166, 177 | `settings/details/<key>`, `settings/<key>` | `settings_handler` | REDIR (`views/course.py:1404`) else JSON | JSON yes (`urls.ts:103`) |
| 168 | `settings/grading/<key>` | `grading_handler` | REDIR else JSON | no direct caller found |
| 170 | `settings/advanced/<key>` | `advanced_settings_handler` | REDIR else JSON | redirect yes (see 1c) |
| 178, 180 | `textbooks/<key>[/<id>]` | textbooks handlers | REDIR (`views/course.py:1683`) else JSON | redirect via `legacyLink`; JSON not found |
| 182 | `videos/<key>[/<id>]` | `videos_handler` | REDIR (`video_storage_handlers.py:808`) else JSON | JSON yes (`urls.ts:123`) |
| 184 | `generate_video_upload_link/<key>` | DRF view | JSON | no |
| 186 | `video_images/<key>/<id>` | `video_images_handler` | JSON | yes |
| 188 | `video_images_upload_enabled` | view | JSON | no |
| 190 | `video_features/` | `get_video_features` | JSON | yes |
| 191-200 | `transcript_preferences/`, `transcript_credentials/`, `transcript_download/`, `transcript_upload/`, `transcript_delete/` | `views/transcript_settings.py`, `views/videos.py` | JSON / file | yes |
| 201 | `transcript_upload_api/` | `transcript_upload_api` | JSON | no |
| 202 | `video_encodings_download/<key>` | view | CSV | yes (backend-supplied URL) |
| 204, 207 | `group_configurations/<key>[/<id>[/<gid>]]` | group config handlers | REDIR (`views/course.py:1878`); JSON GET is 406 | JSON writes yes |
| 212 | `accessibility` | `accessibility` | REDIR or 404 (`views/public.py:62-71`) | n/a |
| 213 | `api/youtube/courses/<key>/edx-video-ids` | DRF view | JSON | no |
| 215 | `api/courses/<key>/bulk_enable_disable_discussions` | DRF view | JSON | no |
| 223, 229 | `signin`, `signup` | redirects to LMS | redirect | n/a |
| 242 | `library/<library_key>?` | `library_handler` | **HTML `library.html`**; JSON list/detail; POST create | HTML yes (legacy library card) |
| 248 | `export_git/<key>` (only if `ENABLE_EXPORT_GIT`) | `export_git` | **HTML `export_git.html`** | no |
| 259-264 | `admin/...` | Django admin, password pages 404, login redirect | Django admin | n/a |
| 269 | `course/<key>/entrance_exam/` (if `ENTRANCE_EXAMS`) | `entrance_exam` | JSON | no |
| 283-292 | `certificates/...` (if `CERTIFICATES_HTML_VIEW`) | `views/certificates.py` | list: REDIR else JSON; others JSON | yes |
| 296-319 | DEBUG only: `urls_dev` (`dev_mode`), media statics, `template/<path>` | `views/dev.py:dev_mode` renders `dev/dev_mode.html`; `debug.views.show_reference_template` renders any template | HTML, dev only | no |
| 340-341 | `404`, `500` | `render_404`, `render_500` | **KEPT** HTML `404.html`, `500.html` | n/a |
| 368-394 | `swagger.*`, `api-docs/...`, `authoring-api/...` | drf-spectacular | API docs UI | n/a |

#### 1b. Included URLconfs

| Mount | URLconf | Kind |
|---|---|---|
| `''` | `openedx.core.djangoapps.user_authn.urls_common` (CMS-only include; LMS uses `urls`) | JSON auth APIs plus `password_reset_confirm` HTML. SHARED WITH LMS code |
| `''` | `common.djangoapps.student.urls` | `activate/<key>` renders Studio templates (see 2.5); the rest is LMS-shared |
| `''` | `openedx.core.djangoapps.xblock.rest_api.urls` | JSON, plus `xblock_v2/xblock_iframe.html` (`openedx/core/djangoapps/xblock/rest_api/views.py:164`), used by the MFE library preview. SHARED WITH LMS |
| `api/toggles/` | `waffle_utils.urls` | JSON |
| `heartbeat`, `''` contentserver, `api/user/`, `help_token/`, `i18n/`, `status/` | shared apps | JSON / redirects / assets. SHARED WITH LMS |
| `api/` | `cms/djangoapps/api/urls.py` -> `v1/urls.py` | JSON (`course_runs` viewset) |
| `api/courses/` | `C/api/urls.py` | JSON (import, validation, quality, `migrate_legacy_content_blocks`) |
| `api/modulestore_migrator/` | `cms/djangoapps/modulestore_migrator/rest_api/urls.py` | JSON. MUST STAY (migration) |
| `api/val/v0/`, `api/tasks/v0/` | `edxval.urls`, `user_tasks.urls` | JSON, external packages |
| `openassessment/fileupload/` | ORA | external |
| `api/learning_sequences/` | learning_sequences | JSON. SHARED WITH LMS |
| `''` | `openedx.core.djangoapps.content.search.urls` (CMS only) | JSON (`api/content_search/v2/studio/`) |
| `api/contentstore/` | `C/rest_api/urls.py` -> `v0`..`v4` | JSON. The only non-JSON view is `vertical_container_children_redirect_view` (`C/rest_api/v1/views/vertical_block.py:148`), a 301 between two API URLs |
| `api/authoring/v1..v4/` | `C/rest_api/v*/authoring_urls.py` | JSON |
| `api/content_tagging/` | content_tagging (CMS only) | JSON |
| `api/` | `openedx_learning.urls` | JSON, external |
| plugin URLs | `get_plugin_url_patterns(ProjectType.CMS)`: content_libraries, content_staging, course_apps, discussions, olx_rest_api, instructor, zendesk_proxy, ... (`pyproject.toml:533-552`) | JSON |

None of the `C/rest_api` views render a template (`rg "render_to_response|render_to_string|render\(request" cms/` finds
only the views listed in section 2 plus e-mail text templates).

#### 1c. The MFE depends on some of the "redirect only" HTML branches

Not removable without an MFE change:

* `/container/<usage_key>`: `MFE:src/course-libraries/ReviewTabContent.tsx:76`,
  `MFE:src/library-authoring/component-info/ComponentUsage.tsx:30`, `MFE:src/editors/data/services/cms/urls.ts:15`.
  Also produced server-side by `xblock_studio_url` (`C/helpers.py:134`) and `"item_url": "/container/{usage_key}"`
  (`C/views/block.py:321`), which reach the MFE through REST payloads.
* `/course/<key>` and `/course/<key>?show=`: `ReviewTabContent.tsx:80`, `MFE:src/import-page/import-stepper/ImportStepper.tsx:25`,
  `MFE:src/export-page/export-modal-error/ExportModalError.tsx:31`.
* `/assets/<course>/`: `MFE:src/course-unit/clipboard/paste-notification/components/ActionButton.jsx:9`,
  `MFE:src/course-outline/page-alerts/PageAlerts.jsx:68`.
* `/settings/advanced/<course>#...`: `MFE:src/editors/containers/ProblemEditor/.../ShowAnswerCard.jsx:40`, `ResetCard.jsx:19`,
  `ScoringCard.jsx:127`.
* `/tabs/<course>`, `/textbooks/<course>`: the course-apps `legacy_link` values shown by Pages & Resources.

Verdict for these branches: **MUST STAY** until the MFE links are changed to MFE-internal routes. Recorded so nobody
deletes the redirects as "obviously dead".

Redirect-only routes with **no** caller in the MFE or in kept templates:
`course_info/<key>` (cms/urls.py:105), `home_library/` (:111), `checklists/<key>` (:118), `howitworks` (:100).
Verdict: **PROBABLY DEAD** (bookmark compatibility only; unchecked: external links, docs, e-mails).
`home/` (:110) is the target of `LOGIN_REDIRECT_URL` and of the `''` redirect, so it stays.

### 2. Views that render HTML and are not on the kept path

#### 2.1 `course_rerun_handler` -> `course-create-rerun.html`. Verdict: DEAD

* `C/views/course.py:357-374`; route `cms/urls.py:125`; template `cms/templates/course-create-rerun.html` (160 lines).
* The MFE serves this page itself: `MFE:src/index.jsx:105` (`<Route path="/course_rerun/:courseId">`) with data from
  `/api/contentstore/v1/course_rerun/<id>` (`MFE:src/generic/data/api.ts:12`, `C/rest_api/v1/views/course_rerun.py:70`).
  The `rerunLink` the MFE gets is a relative path used with the React router (`MFE:src/studio-home/card-item/index.tsx:175`).
* The route name `course_rerun_handler` is still reversed by `_get_rerun_link_for_item` (`C/views/course.py:753-755`),
  used by `C/rest_api/v2/serializers/home.py:51` and `C/views/course.py:1040`. That value is `/course_rerun/<key>`,
  which the MFE treats as its own route. If the Django route is removed, replace the `reverse` with a literal path.
* `get_course_rerun_context` (`C/utils.py:1725`) stays: the REST view uses it.
* Only this view uses `render_to_response` in `views/course.py` (import at line 59 goes too).
* Tests: none found that GET this page as HTML (`rg course_rerun_handler` finds no test).

#### 2.2 `library_handler` -> `library.html` (legacy library authoring). Verdict: DEAD by decree (item 3), with an MFE dependency

* `C/views/library.py:116-136` (`library_handler`), `:138-165` (`_display_library`), `:273-309` (`library_blocks_view`);
  route `cms/urls.py:240-244`; template `cms/templates/library.html` (131 lines). Library-related: yes.
* **MFE still links here.** Legacy library cards use `url` from the home API (`format_library_for_view`,
  `C/views/course.py:746`) and turn it into `STUDIO_BASE_URL/library/library-v1:...`
  (`MFE:src/studio-home/card-item/index.tsx:277-281`, `MFE:src/studio-home/tabs-section/libraries-tab/index.tsx:74`).
  `MFE:src/editors/data/services/cms/urls.ts:10-28` also returns to this page after editing a V1 library block.
  Removing the page needs the card to stop being a link (Migrate and Export remain) and `libraryV1` return URL dropped.
* Other server-side producers of the URL: `xblock_studio_url` for libraries (`C/helpers.py:165`),
  `widgets/header.html:176`, and the POST response of `_create_library` (`library.py:268`).
* Python that only serves the HTML page:
  * `library_blocks_view` HTML half (`library.py:296-309`), `CONTAINER_TEMPLATES` import (also used by the kept path,
    `C/utils.py:2108`), `get_component_templates(library, library=True)`: the `library=True` parameter and the
    `component_not_supported_by_library` branch (`C/views/component.py:199`, `:284-294`, `:363` and `:403`) have this
    one caller (plus `views/tests/test_library.py:387-443`).
* The JSON half of the same view:
  * `GET /library/` -> `_list_libraries` (`library.py:168-198`); `GET /library/<key>` with JSON -> `library_blocks_view`
    JSON (`:286-294`). No MFE caller (`rg "/library/" MFE:src` only finds MFE router paths and the link above). The
    legacy `library_content` editor gets its list from `LibraryToolsService`, not this route.
    Verdict: **PROBABLY DEAD** (unchecked: external API clients).
  * `POST /library/` -> `_create_library` (`:201-270`): creating legacy libraries is dead by decree. The MFE has no caller.
    **But tests depend on it heavily**: `rg -w _create_library` finds 143 hits in tests (shared test helpers create V1
    libraries through this endpoint). Removing it means giving the test helpers a direct modulestore call.
    Verdict: **DEAD** for product purposes, **NEEDS DECISION** on test strategy (migration tests need V1 libraries).
* Must **not** go with it: `user_can_create_library`, `user_can_view_create_library_button`,
  `_user_can_create_library_for_org` (`library.py:51-113`) are still called by `get_home_context` /
  `get_library_context` (`C/utils.py:1546-1578,1680-1708`). Note the MFE reads neither `showNewLibraryButton` nor
  `librariesEnabled` (0 hits in `MFE:src`), so these helpers become dead as soon as those two REST fields are dropped.
* Tests: `C/views/tests/test_library.py` (476 lines; `test_get_lib_edit_html`, `test_get_component_templates`,
  `test_advanced_problem_types`, `test_component_limits` are page-only; the creator-status tests cover the helpers above);
  `C/views/tests/test_container_page.py:99-136` (`test_library_page_preview_html`, `test_library_content_preview_html`);
  `C/tests/test_libraries.py:550`; `C/views/tests/test_helpers.py:64`.

#### 2.3 `export_git` -> `export_git.html`. Verdict: NEEDS DECISION (leaning dead)

* `C/views/export_git.py` (56 lines); route `cms/urls.py:246-251`, registered only when `ENABLE_EXPORT_GIT`;
  template `cms/templates/export_git.html` (71 lines).
* The only link to it is `cms/templates/widgets/header.html:154-156`, which is in the legacy course nav. The MFE has no
  link (`rg export_git MFE:src` is empty), so the page is reachable only by typing the URL.
* `git_export_utils.py` (223 lines) must stay: the `git_export` management command uses it
  (`C/management/commands/git_export.py:24,56`).
* The `EXPORT_GIT` toggle is also read by `cms/djangoapps/models/settings/course_metadata.py:102` (hides the `giturl`
  advanced setting), so the toggle outlives the page.
* Tests: `C/tests/test_export_git.py` (142 lines) is entirely page tests.

#### 2.4 `not_found` / `server_error` -> `error.html`. Verdict: PROBABLY DEAD

* `C/views/error.py:31-38`; routes `cms/urls.py:72-73`; template `cms/templates/error.html` (33 lines).
* These are not Django's error handlers. `handler404`/`handler500` are `render_404`/`render_500` (`cms/urls.py:44-45`),
  which render `404.html`/`500.html` and are also mounted at `/404` and `/500` (`:340-341`).
* Nothing reverses `not_found` or `server_error` (`rg "'not_found'|'server_error'"` finds only the route definitions).
  Unchecked: external config (nginx error pages) pointing at `/not_found` or `/server_error`.

#### 2.5 `activate_account_studio` -> `registration/activation_{complete,invalid}.html`. Verdict: NEEDS DECISION

* `common/djangoapps/student/views/management.py:743-765`, reached at `/activate/<key>` through
  `common.djangoapps.student.urls` (`cms/urls.py:59`). Templates in `cms/templates/registration/` (69 lines).
* It is a Django-rendered Studio page that is not on the keep list. Exercised by `C/tests/tests.py:82`.

#### 2.6 Development-only pages. Verdict: PROBABLY DEAD

* `dev_mode` (`C/views/dev.py`, `cms/urls_dev.py`, `cms/templates/dev/dev_mode.html`, 5 lines): a "sample static view",
  no links to it.
* `template/<path>` -> `debug.views.show_reference_template` (`cms/urls.py:317-319`): renders the UX reference
  templates under `cms/templates/ux/reference/` (legacy Studio pattern library). View code is SHARED WITH LMS; the CMS
  route and CMS `ux/` templates are legacy-only.

#### 2.7 `xblock_view_handler`: the `student_view` "Pages" wrapper. Verdict: PROBABLY DEAD inside a kept view

* `C/views/block.py:268-270` and `:329-342`: when `view_name == student_view`, the fragment is wrapped in
  `component.html` (40 lines), commented "Only the 'Pages' view uses student view in Studio".
* Callers of `/xblock/<key>/student_view`: none in the MFE (`rg student_view MFE:src` finds only the V2 library iframe,
  which uses `/api/xblock/v2/...`), none in `cms/static/js` (only JS mock fixtures). The legacy Pages page is gone.
* The brief lists `student_view` rendering as kept, so this is flagged rather than condemned. Unchecked: third-party
  clients.

### 3. Dead Python in `C/views/` and nearby

Method: for each top-level symbol, `rg -w <name>` over `*.py`, `*.html`, `*.underscore`, `*.js` in the whole repo,
split into test and non-test hits.

| Symbol | Where | Evidence | Verdict |
|---|---|---|---|
| `_accessible_courses_summary_iter` | `C/views/course.py:437-467` | only `C/tests/test_course_listing.py` | DEAD (+ tests) |
| `_accessible_courses_iter_for_tests` | `C/views/course.py:555-580` | only `test_course_listing.py` | DEAD (+ tests) |
| `_accessible_courses_list_from_groups` | `C/views/course.py:583-632` | only `test_course_listing.py` | DEAD (+ tests) |
| `get_xblock_aside_instance` | `C/utils.py:903-914` | zero hits anywhere | DEAD |
| `is_library_content` | `C/helpers.py:94-98` | zero hits anywhere | DEAD |
| `_get_asset_json`, `_update_asset`, `REQUEST_DEFAULTS` | `C/views/assets.py:77-90`, `:18-25` | `_get_asset_json`: one test file; the other two: none | DEAD |
| `get_file_size`, `delete_asset` wrappers | `C/views/assets.py:67-74` | `get_file_size`: one test; `delete_asset`: `views/certificate_manager.py:17` (can import from `asset_storage_handlers`) | DEAD wrappers |
| `convert_video_status`, `get_all_transcript_languages`, `videos_index_html`, `videos_index_json`, `videos_post`, `storage_service_bucket`, `storage_service_key`, `send_video_status_update`, `is_status_update_request`, `validate_transcript_preferences` wrappers | `C/views/videos.py:155-255` | every non-test caller uses the originals in `video_storage_handlers.py`; four are named in `mock.patch` strings in `views/tests/test_videos.py` | DEAD wrappers (about 100 lines) |
| Duplicated constants `WAFFLE_NAMESPACE`, `VIDEO_IMAGE_UPLOAD_ENABLED`, `WAFFLE_STUDIO_FLAG_NAMESPACE`, `ENABLE_VIDEO_UPLOAD_PAGINATION`, `KEY_EXPIRATION_IN_SECONDS`, `VIDEO_SUPPORTED_FILE_FORMATS`, `VIDEO_UPLOAD_MAX_FILE_SIZE_GB`, `MAX_UPLOAD_HOURS`, `VIDEOS_PER_PAGE` | `C/views/videos.py:62-91` | copies of `C/video_storage_handlers.py:63-90`; the flags are declared twice (and `VIDEO_IMAGE_UPLOAD_ENABLED` a third time at `C/utils.py:1797`) | DEAD duplicates |
| `videos_index_html` | `C/video_storage_handlers.py:804-808` | takes `pagination_conf` and ignores it; just redirects | simplify, see pagination below |
| `_generate_pagination_configuration`, `_is_pagination_context_update_request`, `_update_pagination_context` | `C/video_storage_handlers.py:993-1026`, calls at `:209,217-218` | fed only the legacy uploads page; the MFE never posts `id=videos_per_page` (`rg videos_per_page MFE:src` empty) | DEAD |
| `course_index` | `C/views/course.py:796-805` | now a two-line redirect helper with one caller (`:350`) | inline |
| `BETA_COMPONENT_TYPES` | `C/views/component.py:60` | always `[]`, one reader (`:399`) | DEAD constant |
| `should_show_checklists_quality` | `C/config/waffle_utils.py` (whole file, 12 lines) | zero callers; `ENABLE_CHECKLISTS_QUALITY` is otherwise referenced only by migrations | DEAD |
| `get_library_context(request_is_json=False)` non-JSON half | `C/utils.py:1571-1592` | both callers pass a serializer that reads only `libraries` (`C/rest_api/v1/views/home.py:172`, `v3/views/home.py:198`) | DEAD branch (about 20 lines) |
| `get_home_context(no_course=False)` branches | `C/utils.py:1690-1694` | both callers pass `no_course=True` (`v1/views/home.py:85`, `v3/views/home.py:115`) | DEAD branch |
| `tabs_handler` JSON branch + `update_tabs_handler` | `C/views/tabs.py:54-63,95-110` | MFE uses `/api/contentstore/v0/tabs/...`; no legacy JS posts to `/tabs/` | PROBABLY DEAD (unchecked: external clients) |
| `entrance_exam` route | `C/views/entrance_exam.py:58-105`, `cms/urls.py:267-270` | no MFE caller; MFE goes through course details (`C/utils.py:1344-1351`). POST branch reads `request.META.get('http_accept')` (lower case, always `None`), so `'application/json' in None` raises unless `format=json` is posted | PROBABLY DEAD route; helpers `create/update/delete_entrance_exam` stay |
| `/transcripts/{upload,download,choose,rename}` | `C/views/transcripts_ajax.py`, `cms/urls.py:60-65` | MFE uses only `check` and `replace`; the rest are called from `cms/static/js/views/video/transcripts/*` (legacy video editor JS) | DEAD VIA BUILT-IN BLOCKS if that JS belongs only to the built-in video editor (other pass to confirm) |

`__all__` check: every name in every `views/*.py` `__all__` is defined and is routed in `cms/urls.py`, except
`get_course_and_check_access` (helper, widely imported) and `update_tabs_handler` (see above). No stale exports.

### 4. Toggles

#### 4a. `C/toggles.py`

| Toggle (line) | Helper | Read by | Verdict |
|---|---|---|---|
| `ENABLE_EXPORT_GIT` setting (20) | `EXPORT_GIT` | `cms/urls.py:246`, `widgets/header.html:154`, `models/settings/course_metadata.py:102` | stays while `giturl` setting exists; page is 2.3 |
| `contentstore.split_library_on_studio_dashboard` (35) | `split_library_view_on_dashboard` | `C/utils.py:1586,1693,1698` only | **DEAD**: line 1693 is unreachable (`no_course` is always True), and `split_studio_home` is not read by the MFE (`rg splitStudioHome MFE:src` empty) |
| `contentstore.bypass_olx_failure` (49) | `bypass_olx_failure_enabled` | `cms_user_tasks/signals.py:85`, `C/tasks.py:867` | live (import) |
| `legacy_studio.exam_settings` (79) | `exam_setting_view_enabled` | `get_proctored_exam_settings_url` (`C/utils.py:256-265`) only | **DEAD**: no legacy page to fall back to; when on, the helper just returns `''`. Target removal 2025-09-14 |
| `legacy_studio.pdf_editor` (96) | `use_new_pdf_editor` | serializer `:135`, `cms/templates/studio_xblock_wrapper.html:16` | live (opt-out, MFE reads `useNewPdfEditor`) |
| `new_core_editors.use_video_gallery_flow` (114) | `use_video_gallery_flow` | serializer `:219`, `studio_xblock_wrapper.html:17` | live |
| `contentstore.individualize_anonymous_user_id` (132) | same name | `C/views/preview.py:195` | live (kept path) |
| `contentstore.use_react_markdown_editor` (151) | same name | serializer `:213` | live |
| `contentstore.new_studio_mfe.use_new_video_uploads_page` (171) | `use_new_video_uploads_page` | serializer `:147` | live (MFE-only meaning) |
| `legacy_studio.course_outline` (194) | none | **nothing** (`rg LEGACY_STUDIO_COURSE_OUTLINE` and `rg "legacy_studio.course_outline"` hit only the definition) | **DEAD** |
| `contentstore.mock_video_uploads` (205) | `use_mock_video_uploads` | video/transcript storage handlers | live |
| `contentstore.default_enable_flexible_peer_openassessments` (226) | same name | `C/views/course.py:1222,1296` | live |
| `ENABLE_CONTENT_LIBRARIES` setting (249) | via `libraries_v1_enabled`/`libraries_v2_enabled` | also `cms/urls.py:240` (truthiness bug, see Summary) | live; deprecated since Sumac |
| `...disable_legacy_libraries` (264) | `libraries_v1_enabled` | `C/utils.py`, `C/views/library.py:67,122` | live until V1 listing goes |
| `...disable_new_libraries` (292) | `libraries_v2_enabled` | `C/utils.py:417,481,1703`, `C/views/component.py:478`, `widgets/header.html:41` | live |
| `contentstore.enable_course_optimizer` (320), `..._check_prev_run_links` (341) | same names | serializer, `C/utils.py:366`, tasks, REST views | live |

Other flags near this area:

* `studio.enable_video_upload_pagination` (`C/video_storage_handlers.py:74`, duplicated `C/views/videos.py:75`):
  read only by `_generate_pagination_configuration` (`:998`), whose result is discarded. **DEAD**.
* `contentstore.enable_checklists_quality` (`C/config/waffle.py:21`): no runtime reader. **DEAD** (keep the name
  importable for old migrations, or inline the string there).
* `discussions.pages_and_resources_mfe` (`ENABLE_PAGES_AND_RESOURCES_MICROFRONTEND`): read by
  `get_pages_and_resources_url` (`C/utils.py:249`) and `widgets/header.html:39`. Defined outside CMS; out of scope, but
  it still gates a legacy-vs-MFE choice.
* No `new_studio_mfe.use_new_*` flags remain anywhere in Python (`rg "use_new_" -g '*.py'` finds only the serializer).
* `C/tests/test_course_settings.py:4-11` still carries the "remove each `override_waffle_flag(toggles.LEGACY_STUDIO_*)`"
  TODO; there are no such overrides left, so the comment is stale.

#### 4b. Waffle-flags REST endpoint (issue #37497)

`C/rest_api/v1/serializers/course_waffle_flags.py` and `C/rest_api/v1/views/course_waffle_flags.py`.

Hard-coded to `True` (15 fields), none read by the MFE (`rg "useNew[A-Z]" MFE:src` finds only `useNewVideoUploadsPage`
and `useNewPdfEditor`):

1. `use_new_home_page` (`:44`)
2. `use_new_custom_pages` (`:56`)
3. `use_new_schedule_details_page` (`:68`)
4. `use_new_advanced_settings_page` (`:80`)
5. `use_new_grading_page` (`:86`)
6. `use_new_updates_page` (`:98`)
7. `use_new_import_page` (`:110`)
8. `use_new_export_page` (`:116`)
9. `use_new_files_uploads_page` (`:122`)
10. `use_new_course_outline_page` (`:149`)
11. `use_new_unit_page` (`:159`)
12. `use_new_course_team_page` (`:171`)
13. `use_new_certificates_page` (`:177`)
14. `use_new_textbooks_page` (`:183`)
15. `use_new_group_configurations_page` (`:195`)

Verdict: **DEAD** (about 110 lines of serializer, plus the docstring example in the view `:47-67`, the fixture in
`C/rest_api/v1/views/tests/test_course_waffle_flags.py:21-41`, and `docs/cms-openapi.yaml:3032-3049`).

Still computed and still read by the MFE (`MFE:src/data/api.ts:78-87`): `use_new_pdf_editor`,
`use_new_video_uploads_page`, `enable_course_optimizer`, `use_react_markdown_editor`, `use_video_gallery_flow`,
`enable_course_optimizer_check_prev_run_links`, `enable_authz_course_authoring`. The MFE also has a default for
`enableNotifications`, which this serializer does not send.

#### 4c. Settings

| Setting | Where | Readers | Verdict |
|---|---|---|---|
| `STUDIO_FRONTEND_CONTAINER_URL` | n/a | no hits in the repo | already removed |
| `GITHUB_PUSH` | `cms/envs/common.py:74` | none | DEAD |
| `UPLOAD_CHUNK_SIZE_IN_MB` | `cms/envs/common.py:961` | none | DEAD |
| `MAX_ASSET_UPLOAD_FILE_SIZE_URL` | `cms/envs/common.py:968` | none | DEAD |
| `REQUIRE_JS` (CMS) | `cms/envs/common.py:640` | none (LMS copy is read by `lms/templates/main.html`; CMS templates do not read it) | DEAD |
| `ENABLE_LIBRARY_INDEX` | `cms/envs/common.py:142`, `test.py:155`, `devstack.py:153` | only `cms/envs/production.py:283` (decides whether to set `ELASTIC_FIELD_MAPPINGS`); no library indexer class exists (`rg LibrarySearchIndexer` empty) | DEAD |
| `MAKO_TEMPLATE_DIRS_BASE.append(.../pipeline_js/templates)` | `cms/envs/common.py:300` | directory `cms/djangoapps/pipeline_js/templates` does not exist (the app holds only `js/xmodule.js`) | DEAD line |
| `DEPRECATE_OLD_COURSE_KEYS_IN_STUDIO` | `cms/envs/common.py:182` | only `cms/templates/widgets/deprecated-course-key-warning.html:12`, included from `base.html:140` with `context_course` | DEAD once 2.1-2.3 go (error pages have no `context_course`) |
| `ENABLE_EXAM_SETTINGS_HTML_VIEW` | `openedx/envs/common.py:1234` | `xmodule/course_block.py:51`, which marks six proctoring fields `deprecated` in Advanced Settings (`:865-926`) | NEEDS DECISION: no "HTML view" exists any more; the setting now only hides fields. Rename or hard-code |
| `ENABLE_EXPORT_GIT`, `GIT_REPO_EXPORT_DIR`, `GIT_EXPORT_DEFAULT_IDENT` | `cms/envs/common.py:493-505`, `test.py:48-49` | management command and `course_metadata.py` | stay (see 2.3) |
| `ENABLE_VIDEO_UPLOAD_PIPELINE`, `VIDEO_UPLOAD_PIPELINE` | `cms/envs/common.py:125,682` | `course_metadata.py`, `video_storage_handlers.py` (REST) | live |
| `ADVANCED_PROBLEM_TYPES` | `cms/envs/common.py:979` | `C/views/component.py:64,365` (`get_component_templates`, used by the REST unit API) | live |
| `LIBRARY_BLOCK_TYPES` | `cms/envs/common.py:990` | `C/utils.py:2086` (`is_collapsible`, `is_fullwidth_content` for `library_content`) | live while legacy RCB renders in the unit iframe |
| `DISABLE_LIBRARY_CREATION` | `cms/envs/common.py:201` | `C/views/library.py:93` only | dies with `showNewLibraryButton` (2.2) |
| `PIPELINE['STYLESHEETS']`, `PIPELINE['JAVASCRIPT']`, `base_vendor_js` | `cms/envs/common.py:531-634` | Mako `static_content.html` helpers in kept templates | detailed verdicts belong to the assets pass; `course-unit-mfe-iframe-bundle` and `base_vendor` are on the kept path |
| `WEBPACK_LOADER`, `REQUIRE_BASE_URL`, `REQUIRE_DEBUG`, `REQUIRE_BUILD_PROFILE`, `STATICI18N_*` | `openedx/envs/common.py:2317-2381` | shared | SHARED WITH LMS |
| `JS_ENV_EXTRA_CONFIG` | not a Django setting; env var read by `webpack.*.config.js` and `xmodule/js/src/html/edit.js:181,213` | built-in HTML block editor JS | DEAD VIA BUILT-IN BLOCKS (other pass to confirm) |
| `CONTEXT_PROCESSORS` | `openedx/envs/common.py:519-529` | shared; none are Studio-page specific. There is no CMS-only context processor | nothing to remove |
| `TEMPLATES` "preview" engine | `cms/envs/common.py:313-325` | renders LMS templates for block previews | MUST STAY |
| `CMS_SEGMENT_KEY`, `HOTJAR_ID` | `cms/envs/common.py:80,295` | `widgets/segment-io*.html`, `base.html`, `container_editor.html` | on kept templates; whether analytics belongs in the iframes is a breadcrumb |
| INSTALLED_APPS `require`, `pipeline`, `webpack_loader`, `statici18n`, `sekizai`, `wiki`, `django_notify`, `mptt`, `lms.djangoapps.course_wiki` | `cms/envs/common.py` INSTALLED_APPS | static-asset and wiki infrastructure | assets pass; `wiki`/`sekizai`/`mptt` look unrelated to any Studio page but may be needed for model imports. Not checked |

### 5. Tests that exist only for dead views or toggles

| Test | Size | Covers | Note |
|---|---|---|---|
| `C/tests/test_export_git.py` | 142 lines | `export_git` page (2.3) | whole file |
| `C/views/tests/test_library.py` | 476 lines | `library_handler` (2.2) | page tests go; creator-status tests (`:58-158`) follow the helpers |
| `C/views/tests/test_container_page.py:99-136` | 2 tests | library page preview | part of file; the rest tests the kept embed view |
| `C/tests/test_libraries.py` | 1032 lines | legacy library authoring via `/library/` and `/xblock/` | libraries pass to judge; uses `library_handler` at `:550` |
| `C/tests/test_course_listing.py` | 1024 lines | includes the three test-only course iterators (section 3); 25 hits | rewrite or drop those cases |
| `C/views/tests/test_exam_settings_view.py` | 55 lines | five "HTML redirects to MFE" assertions | misnamed; keep only while the redirects stay |
| `C/views/tests/test_tabs.py:49-185` | about 135 lines | legacy `tabs_handler` JSON and `test_tab_preview_html` (student_view wrapper, 2.7) | `PrimitiveTabEdit` (`:186+`) is live |
| `C/views/tests/test_entrance_exam.py` | 339 lines | `entrance_exam` route | only if the route is removed |
| `C/rest_api/v1/views/tests/test_course_waffle_flags.py:21-36` | fixture | the 15 hard-coded fields | trim |
| `C/views/tests/test_videos.py` | patches of `views.videos.*` wrappers | section 3 | repoint to `video_storage_handlers` |
| `C/tests/tests.py:115-175` | `test_private_pages_auth`, `test_inactive_session_timeout` | assert the HTML redirects of legacy routes | follow 1c decisions |
| `C/tests/test_request_event.py` | 39 lines | `/event` no-op | live while `logger.js` is loaded |

## Must stay

* `container_embed_handler` (`C/views/component.py:171-196`) and `container_chromeless.html`; `xblock_edit_view`
  (`C/views/block.py:360-397`) and `container_editor.html`; `xblock_view_handler` (`C/views/block.py:191-357`) with
  `studio_xblock_wrapper.html`, `html_error.html`, `visibility_editor.html`; all of `C/views/preview.py`
  (`preview_handler`, `get_preview_fragment`, `_studio_wrap_xblock`, `StudioPartitionService`,
  `views/session_kv_store.py`); `component_handler`; `xblock_resource`.
* `get_container_handler_context` (`C/utils.py:1990-2116`) with `get_component_templates`, `CONTAINER_TEMPLATES`,
  `get_unit_tags`, `get_sibling_urls`, `get_library_content_picker_url`, `_get_component_templates_for_xblock`.
  It feeds both kept templates and the REST unit API (`C/rest_api/v1/views/vertical_block.py:139`). Every key in the
  context is consumed by one or the other (checked key by key against `ContainerHandlerSerializer` and the two templates).
* `render_404` / `render_500` and `404.html` / `500.html` / `base.html`; `jsonable_error`.
* `xblock_container_handler` (kept JS model `xblock_container_info.js`), `xblock_outline_handler`, `xblock_handler`,
  `course_handler` JSON (`?format=concise` is the `outlineURL` of the kept unit iframe, `container_chromeless.html:194`),
  `/event`, `/organizations`.
* The redirects listed in 1c, until the MFE stops linking to Studio URLs.
* Legacy libraries: `export_handler` for library keys (`MFE:src/studio-home/data/api.ts:81`), `get_library_context`,
  `format_library_for_view`, `_accessible_libraries_iter`, `libraries_v1_enabled`,
  `api/modulestore_migrator/`, `api/courses/v1/migrate_legacy_content_blocks/`.
* `git_export_utils.py` and the `git_export` management command.
* `LoginRedirectToUnauthorizedMiddleware` (`C/middleware.py`): new, serves the MFE.
* `C/toggles.py` flags marked live in 4a; the seven computed waffle-flag fields in 4b.

## Needs a decision

1. **Export to Git page** (2.3): no MFE replacement and no MFE link. Remove outright (management command remains), or
   port a link/action to the MFE?
2. **Legacy library page link in the MFE** (2.2): the Studio Home legacy-library card still opens `library.html`.
   The page cannot go until the card stops linking. Also decide what the test suite uses to create V1 libraries once
   `POST /library/` is gone.
3. **`/not_found`, `/server_error`, `error.html`** (2.4): a second pair of error pages next to the real handlers. Keep
   one pair?
4. **Studio account activation pages** (2.5): `/activate/<key>` renders Studio templates. Keep, or redirect to LMS?
5. **`ENABLE_EXAM_SETTINGS_HTML_VIEW`** (4c): now only marks proctoring advanced settings as deprecated. Rename,
   hard-code True, or leave.
6. **`student_view` wrapper in `xblock_view_handler`** (2.7): the brief keeps `student_view`; the `component.html`
   wrapper around it appears to have no caller.
7. **Legacy JSON branches with no MFE caller**: `tabs_handler` POST, `GET /library/`, `grading_handler` JSON,
   `textbooks_*` JSON, `entrance_exam`, `orphan_handler`, `generate_video_upload_link`, `video_images_upload_enabled`,
   `transcript_upload_api`, `api/youtube/.../edx-video-ids`, `bulk_enable_disable_discussions`. These are APIs, so out
   of this audit's strict scope, but most have `/api/contentstore/` equivalents. Worth a separate API-deprecation pass.
8. **Unused REST fields that keep legacy helpers alive**: `libraries_enabled`, `show_new_library_button`,
   `split_studio_home`, `taxonomy_list_mfe_url`, `taxonomies_enabled`, `allow_unicode_course_id` in
   `StudioHomeSerializer` (`C/rest_api/v1/serializers/home.py:49-84`) have no reader in `MFE:src`.
9. **Dev-only pages** (2.6): `dev_mode` and the CMS `template/<path>` route with `cms/templates/ux/`.

## Breadcrumbs

* **Header on the kept path.** `container_chromeless.html` and `container_editor.html` do not inherit `base.html`, so
  after 2.1-2.3 the only pages that include `widgets/header.html` are 404/500/error, which never have `context_course`
  or `context_library`. All of the course and library nav in `header.html` (about 200 of 252 lines) and the helpers
  only it uses (`get_optimizer_url` `C/utils.py:361`, `get_course_libraries_url` `:476`, the `checklists_handler`
  reverse) become unreachable. Template pass should confirm.
* **Orphan templates** seen while tracing (for the template pass): `cms/templates/export.html` (214 lines) and
  `import.html` (194 lines) are rendered by no view; `cms/templates/fragments/standalone-page-*.html` are used only by
  `openedx/core/djangoapps/plugin_api/views.py:135` (shared).
* **`get_container_handler_context` does double duty.** A split into "what the iframe templates need" (`xblock`,
  `xblock_info`, `templates`, `component_templates`, `action`, `is_unit_page`, `outline_url`, `user_clipboard`,
  `is_fullwidth_content`, `library_content_picker_url`, `context_course`) and "what the REST API needs" would let the
  iframe path skip `get_sibling_urls`, ancestor walking and `course_sequence_ids`.
* **`xblock_edit_view`** builds the whole container context and a preview fragment only to pass `xblock_info`,
  `templates` and `resources` to `container_editor.html` (`C/views/block.py:383-397`).
* **`handle_videos` / `handle_assets` HTML branches** are single redirects wrapped in helper functions
  (`videos_index_html`, `_asset_index`); `get_response_format` and `request_response_format_is_json`
  (`C/utils.py:1526-1531`) exist only for `handle_assets`.
* **`views/__init__.py` star-imports** every view module; `cms/urls.py` could import the handful it needs and the
  `__all__` lists could go.
* **`method_override` middleware** (`cms/envs/common.py` MIDDLEWARE) exists for Backbone `X-HTTP-Method-Override`.
  Check whether the kept iframe JS still needs it.
* **`cms/urls.py:240`** truthiness bug (Summary). Either call `.is_enabled()` or drop the condition.
* **`course_notifications_handler`**: the HTML branch is a bare 404 and PUT/POST raise `NotImplementedError`
  (`C/views/course.py:243-258`); could be a small DRF view.
* Not finished: I did not enumerate each `C/rest_api` route against MFE callers one by one (only confirmed none render
  HTML), did not audit Django admin pages, and did not check external repos (edx-val, ORA, plugins) for calls into
  legacy Studio routes. The settings scan for `openedx/envs/common.py` was limited to the names in the brief; a
  name-by-name scan mostly surfaces Django/Celery settings read by frameworks.
