# 05: Legacy Content Libraries (V1) and the legacy Randomized Content Block

Audit pass 5 of 7. Repos and criteria as in [the audit summary](../legacy-studio-dead-code-audit.md). Paths starting `cms/`, `xmodule/`, `lms/`,
`common/`, `openedx/` are in `openedx-platform`; paths starting `src/` are in
`frontend-app-authoring`. Nothing was modified and no tests were run.

## Summary

* **The removal was not completed on the platform side.** Only PR #38719 (user access, import and
  export pages) landed. View handlers, URL routes and templates, the `libraries_v1_enabled` flag,
  static assets, permissions and REST APIs, block authoring UI and `LegacyLibraryToolsService`
  are all still present.
* **The Django V1 library view/edit page is still served.** `GET /library/library-v1:Org+Lib`
  renders `cms/templates/library.html` with the full add/edit/duplicate/delete component UI
  (`cms/urls.py:240-244`, `views/library.py:138-165,273-309`). Only the links to it were removed.
  `test_library.py::test_get_lib_edit_html` still asserts it returns 200.
* **V1 libraries can still be created and edited over HTTP**: `POST /library/` creates one
  (`views/library.py:201-270`), `POST/PUT/DELETE /xblock/...` with `lib-block-v1:` keys still
  add, edit, duplicate and delete components (`xblock_storage_handlers/view_handlers.py:367,865`),
  and the `import_content_library` management command still creates and imports them.
* **New `library_content` blocks can still be created**, and PR #38930 made one path more visible:
  with `'library'` gone from `COMPONENT_TYPES`, nothing puts `library_content` in the `categories`
  set any more, so any course whose `advanced_modules` contains `library_content` (the historical
  way to enable the block) now gets "Randomized Content Block" in the **Advanced** tab
  (`views/component.py:61,410-431`). The MFE creates it via its generic advanced branch. The
  plain `POST /xblock/` with `category=library_content`, duplicate, copy/paste and course import
  also still create them.
* **None of the block's authoring side was stripped.** The library picker, problem-type filter,
  `upgrade_and_sync` ("Update now"), `post_editor_saved` auto-sync, the edit/update validation
  messages and all of `LegacyLibraryToolsService` are intact (`xmodule/library_content_block.py`,
  `xmodule/library_tools.py`, `content_libraries/tasks.py:416-546`). The MFE still opens the
  block's `studio_view` in the legacy edit modal, where the picker and filter are live.
* **Removing the `library_handler` route is not a pure deletion**: the kept listing API reverses
  it for each library's `url` (`views/course.py:744`), as do `helpers.py:165` and
  `widgets/header.html:176`. Those must change in the same PR or the listing API will 500.
* **The home API still does V1 work nobody reads**: `get_library_context()` is called with
  `request_is_json=False` by both REST views, so it builds a 15-key legacy-page context
  (including the course-creator write-on-GET) and the serializer keeps only `libraries`
  (`utils.py:1571-1592`). `get_home_context()` is only ever called with `no_course=True`, so its
  libraries branch is unreachable (`utils.py:1693-1694`).
* **Dead toggles and settings**: `DISABLE_LIBRARY_CREATION`, `ENABLE_LIBRARY_INDEX`,
  `SPLIT_LIBRARY_ON_DASHBOARD`, `LIBRARY_BLOCK_TYPES`, and `ENABLE_LIBRARY_AUTHORING_MICROFRONTEND`
  / `LIBRARY_AUTHORING_MICROFRONTEND_URL` in the mock YAML. `libraries_v1_enabled` /
  `DISABLE_LEGACY_LIBRARIES` now only gates the kept listing (needs a decision).
* **MFE is mostly clean.** The legacy listing survives only inside the migration wizard. What
  dangles: V1-library branches in the block editors (they return to the removed legacy page),
  dead Redux state and flags (`librariesV1Enabled`, `fetchLibraryDataSuccess`,
  `libraryLoadingStatus`), the never-rendered `MigrateLegacyLibrariesAlert`, the non-select
  branch of `LibrariesList` that would link to the legacy page, and a few constants and messages.
* Rough size of what can go: about 2,600 lines of platform tests in four dedicated files plus
  parts of six more, about 900 lines of Python, about 1,700 lines of JS, specs and templates,
  and about 150 lines in the MFE.

## Findings

### A. APIs that still reach or create V1 authoring (behaviour changes to announce)

These are live endpoints with no remaining UI. Removing each one is a breaking API change.

| # | Endpoint or command | Evidence | Verdict |
|---|---|---|---|
| A1 | `POST /library/` creates a V1 library and makes the caller its admin | `cms/urls.py:240-244`; `views/library.py:126-129,201-270` | DEAD |
| A2 | `GET /library/` returns a JSON list of V1 libraries (`org`, `text_search` filters) | `views/library.py:135,168-198` | DEAD. No caller in the MFE (`rg "/library/'"`, `home_library`); the MFE uses `/api/contentstore/v1/home/libraries` |
| A3 | `GET /library/<key>` with `Accept: application/json` or `?format=json` returns library metadata and block list | `views/library.py:158-165,287-296` | DEAD. No MFE or platform caller found |
| A4 | `GET /library/<key>` (HTML) renders the legacy library page | `views/library.py:298-309`, `cms/templates/library.html` | DEAD |
| A5 | `POST /xblock/` with a `lib-block-v1:` `parent_locator` creates a component in a V1 library; also duplicate into a library | `view_handlers.py:865-880` (create), `367-378` (duplicate) | DEAD |
| A6 | `PUT/PATCH/DELETE /xblock/<lib-block-v1 key>` edit and delete V1 library components; `GET /xblock/<key>/container_preview` etc. render them | No library-specific guard; `_get_xblock_authz_permission` deliberately falls back to legacy roles for `LibraryUsageLocator` (`view_handlers.py:184-188`) | DEAD for write. Read/render is only needed if something still previews V1 library blocks; I found no such caller in the MFE or the migrator |
| A7 | `course_team/<library-v1 key>/<email>` JSON API grants `instructor`/`staff` on a V1 library | `cms/urls.py:105` uses `COURSELIKE_KEY_PATTERN`; `views/user.py:76-164` | DEAD, and currently broken: #38719 removed the `not is_library` guard, so a successful role grant on a library key now reaches `CourseEnrollment.enroll(user, library_key)` (`user.py:160-163`), which I expect to fail for a non-course key (not run). The `library_user` role can no longer be granted by any API |
| A8 | `./manage.py cms import_content_library <archive> <user>` creates and imports a V1 library | `management/commands/import_content_library.py:97-118` | DEAD by decree (V1 import, V1 create). 118 lines |
| A9 | `POST /xblock/` with `category=library_content` creates a new Randomized Content Block in any split course (no check against `advanced_modules`) | `view_handlers.py:882-890`; `xmodule/library_content_block.py` has no creation guard | DEAD by decree |
| A10 | "Advanced" tab offers `library_content` when the course's `advanced_modules` lists it | `views/component.py:61` (`ADVANCED_COMPONENT_TYPES` = all entry points minus `COMPONENT_TYPES`), `:410-431`. Before #38930 the removed loop did `categories.add('library_content')`, which suppressed it. MFE: `src/course-unit/add-component/AddComponent.tsx:189-212` and `src/course-unit/unit-sidebar/AddSidebar.tsx` `COMPONENT_TYPES.advanced` branch | DEAD, and a regression from #38930. Fix: exclude `library_content` (and `library`, see A11) from `ADVANCED_COMPONENT_TYPES` |
| A11 | Same mechanism now exposes the `library` (LibraryRoot) entry point as an advanced component if a course lists `library` in `advanced_modules` | `'library'` was in `COMPONENT_TYPES` before #38930; `pyproject.toml:452`. `common/test/data/scoreable/course/course.xml:1` has such a list | DEAD (edge case) |
| A12 | Duplicating an unmigrated `library_content` block creates a new one and queues `duplicate_children` | `library_content_block.py:300-316`, `library_tools.py:110-133`, `utils.py:1149-1154` | NEEDS DECISION (see section G) |
| A13 | Copy/paste of an unmigrated `library_content` block creates a new one and syncs from the V1 library | `library_content_block.py:318-330`, `helpers.py:618-622` | NEEDS DECISION |
| A14 | Course OLX import creates `library_content` blocks and, the first time, syncs children from the V1 library | `xmodule/modulestore/xml_importer.py:912-960` | NEEDS DECISION |
| A15 | `upgrade_and_sync` handler on a `library_content` block ("Update now") | `library_content_block.py:243-273` | DEAD by decree |
| A16 | Saving `source_library_id` or `capa_type` through `PUT /xblock/<key>` re-syncs from the V1 library | `library_content_block.py:536-550` | DEAD by decree |

### B. `cms/djangoapps/contentstore/views/library.py` and its routes

| Thing | Verdict | Evidence and what changes with it |
|---|---|---|
| `library_handler`, `_display_library`, `_list_libraries`, `_create_library`, `library_blocks_view` (`library.py:115-309`) | DEAD | Only route is `cms/urls.py:240-244`. Other references are `reverse()` calls, listed below |
| `_user_can_create_library_for_org`, `user_can_create_library`, `user_can_view_create_library_button` (`library.py:51-112`) | DEAD | `user_can_create_library` is used only by `_create_library` and `test_library.py`. `user_can_view_create_library_button` feeds `show_new_library_button` (`utils.py:1577,1707`), which the MFE does not read (see D). Note the same-named `content_libraries.api.user_can_create_library` is the V2 one and is live |
| `cms/urls.py:51-52` `LIBRARY_KEY_PATTERN`, `:240-244` route | DEAD | |
| `views/__init__.py:13` `from .library import *` | DEAD | Whole module can be deleted (309 lines) once the helpers above are gone |
| `utils.py:689-693` `reverse_library_url` | DEAD after its callers | Callers: `library.py:268`, `views/course.py:744`, `helpers.py:165`, `tests/test_libraries.py:550` |
| `views/course.py:744` `'url': reverse_library_url('library_handler', ...)` in `format_library_for_view` | Dangling link in a kept API | The kept listing returns `url: "/library/library-v1:..."`. Must be dropped or blanked in the same change that removes the route. Serializer field: `rest_api/v1/serializers/home.py:26`. MFE type: `src/studio-home/data/api.ts:61` |
| `helpers.py:163-165` `xblock_studio_url` branch for `category == 'library'` | DEAD | Reached from `create_xblock_info` (`view_handlers.py:1413`) and `studio_xblock_wrapper.html:19` only when rendering a library root. Return `None` instead |
| `cms/templates/library.html` (131 lines) | DEAD | Rendered only at `library.py:303` |
| `cms/templates/widgets/header.html:173-183` `% elif context_library:` | DEAD | `context_library` is only set at `library.py:305` |
| `cms/templates/base.html:36-37`, `cms/templates/container_chromeless.html:42-43` `context_library` title branch | DEAD | Same reason |
| `cms/envs/help_tokens.ini`: `team_library` (:14), `import_library` (:16), `export_library` (:18), `content_libraries` (:21) | PROBABLY DEAD | `content_libraries` is used only by `library.html:4`. The other three had their pages removed in #38719. All four are still returned by the help-URLs API (`utils.py:1514-1523`) and typed in the MFE (`src/help-urls/data/api.ts:13,18,25,34`), but no MFE code reads them (`rg "exportLibrary\|importLibrary\|teamLibrary\|contentLibraries\b" src`). The docs pages they point at are being removed (docs.openedx.org#1547) |
| `views/user.py` + `cms/urls.py:105` | Cut | Change `COURSELIKE_KEY_PATTERN` to `settings.COURSE_KEY_PATTERN` on `course_team_handler` (see A7) |
| `cms/urls.py:141-144` import and import-status routes | Cut | Use `COURSE_KEY_PATTERN`; then drop the `LibraryLocator` 404 guard at `views/import_export.py:87-90` and its test (`test_import_export.py:732-741`) |
| `cms/urls.py:152-155` `export_output`, `export_status` | Cut | Library export is synchronous now, so these never see a library key. Only `export_handler` (`:150`) needs the course-like pattern |
| `cms/urls.py:211` `api/youtube/courses/{COURSELIKE_KEY_PATTERN}/edx-video-ids` | Not checked | Outside my area; uses the same pattern |

### C. Component creation and container context

| Thing | Verdict | Evidence |
|---|---|---|
| `get_component_templates(courselike, library=False)`: the `library` parameter, `component_not_supported_by_library` (`component.py:284-294`), `and not library` (`:363`), early return (`:402-404`) | DEAD | Only `library.py:301` and `test_library.py:395,414` pass `library=True` |
| `component.py:66` `LIBRARY_BLOCK_TYPES` and `cms/envs/common.py:990-995` setting | DEAD as a setting | The only consumer left is `utils.py:2086-2087`, which uses it to compute `is_library_xblock` for `is_collapsible` and `is_fullwidth_content` in the container context. Replace with a literal `xblock.category == 'library_content'` (or `in ('library_content', 'itembank')` if that was the intent; check with the templates pass) |
| `helpers.py:94-98` `is_library_content` | DEAD | No callers anywhere (`rg "is_library_content\b"` finds only the definition); its import was dropped by #38985 |
| `view_handlers.py:132-142` `_is_library_component_limit_reached`, `:367-378`, `:865-880` | DEAD | V1 library create/duplicate guards. `MAX_BLOCKS_PER_CONTENT_LIBRARY` itself stays (V2 `content_libraries/api/blocks.py:526`, migrator `read_api.py:288`) |
| `view_handlers.py:184-188` (authz skip), `:1174-1178`, `:1271-1281`, `:1323` (`is_library_block`) | DEAD with A6 | Only matter when `/xblock/` handlers are called with V1 library keys |
| `views/block.py:279-298,319-320` `enable_paging` / `page_number` / `page_size` / `force_render` on `xblock_view_handler` | DEAD | Read only by `LibraryRoot.render_children` (`library_root_xblock.py:68-94`) |
| `views/preview.py:124-128,245-248` `render_child_placeholder` | DEAD | Called only at `library_root_xblock.py:99` |
| `views/preview.py` `show_preview` in wrapper context and `studio_xblock_wrapper.html:81-83,286` `show_preview` branches | DEAD | `show_preview` is set only by `LibraryRoot` (`library_root_xblock.py:88,94`); default is `True` |
| `studio_xblock_wrapper.html:224-232` `is_course` guard on Copy | DEAD branch | Always a course once V1 library blocks are not rendered here |

### D. Studio home and listing API (the listing is kept; most of the rest is not)

| Thing | Verdict | Evidence |
|---|---|---|
| `GET /api/contentstore/v1/home/libraries`, `GET /api/contentstore/v3/home/libraries/`, `GET /api/authoring/v3/home/libraries/` | MUST STAY (one of them) | MFE calls only the v1 path (`src/studio-home/data/api.ts:5,77`). The other two are duplicates under FC-0118 (#39128, #39349) |
| `utils.py:1571-1592` non-JSON branch of `get_library_context` | DEAD work | Both REST views call `get_library_context(request)` with the default `request_is_json=False` (`rest_api/v1/views/home.py:172`, `v3/views/home.py:198`), then serialize with `LibraryTabSerializer`, which has one field, `libraries`. So 15 context keys are computed and discarded, including `_get_course_creator_status` (the write-on-GET that #39238/#39310 call out). Cut: always return `data`; delete the parameter |
| `utils.py:1693-1694` libraries branch of `get_home_context` | DEAD | Every caller passes `no_course=True` (`rest_api/v1/views/home.py:85`, `v3/views/home.py:115`), so `libraries` is always `[]` |
| Home payload keys `libraries`, `libraries_enabled`, `libraries_v1_enabled`, `show_new_library_button`, `split_studio_home` (`utils.py:1698-1707`, `rest_api/v1/serializers/home.py:68-78`, `docs/cms-openapi.yaml:3246,7005,7045`) | DEAD for the MFE; live API schema | MFE reads none of them: `rg "librariesEnabled\|showNewLibraryButton\|splitStudioHome\|librariesV1Enabled" src` finds only a type declaration and mocks. Removal is a schema change; #39263 covers deprecating this endpoint |
| `toggles.py:28-60` `SPLIT_LIBRARY_ON_DASHBOARD` / `split_library_view_on_dashboard` | DEAD | Only feeds the dead branch and the unread `split_studio_home` key |
| `toggles.py:253-278` `DISABLE_LEGACY_LIBRARIES` / `libraries_v1_enabled` | NEEDS DECISION | Remaining real effect: `utils.py:1554` hides all V1 libraries from the kept listing when the flag is on. Other uses are dead (`library.py:67,122`) or unread outputs. Docstring at `toggles.py:273` is wrong (says V2) |
| `toggles.py:239-251` `ENABLE_CONTENT_LIBRARIES` | Cut | Its use at `cms/urls.py:240` goes with the route. Still gates `libraries_v2_enabled` (keep). `test_library.py:159` overrides it |
| `cms/envs/common.py:196-201` `DISABLE_LIBRARY_CREATION`; `cms/envs/mock.yml:391`, `lms/envs/mock.yml:541`; toggle warning at `common.py:193` | DEAD | Read only at `library.py:91`. V2 creation does not use it (`content_libraries/api/libraries.py:246-259`) |
| `cms/envs/common.py:142`, `test.py:155`, `devstack.py:153` `ENABLE_LIBRARY_INDEX`; `production.py:283` | DEAD | The V1 library indexer is gone (`rg "LibrarySearchIndexer"` finds nothing). Only use is the `or` at `production.py:283` |
| `cms/envs/mock.yml:425` `ENABLE_LIBRARY_AUTHORING_MICROFRONTEND`, `:514` and `lms/envs/mock.yml:736` `LIBRARY_AUTHORING_MICROFRONTEND_URL` | DEAD | No Python reads either name |
| `views/course.py:715-726` `library_listing` + `cms/urls.py:113` `home_library` | Not mine | Redirect to the MFE `/libraries` tab. Leave to the routes pass |
| `views/course.py:2087-2106` `get_allowed_organizations_for_libraries` | MUST STAY | Used by V2 (`content_libraries/rest_api/libraries.py:242`) and MFE `CreateLibrary.tsx:106` |

### E. Import, export, tasks, management commands

| Thing | Verdict | Evidence |
|---|---|---|
| `views/import_export.py:353-364` synchronous library export in `export_handler`; `tasks.py:381-395` `create_export_tarball` library branch; `xmodule/modulestore/xml_exporter.py:305-369` | MUST STAY | MFE Export button: `src/studio-home/data/api.ts:81`. Added by #38920 |
| `tasks.py:360-361` library branch of the `export_olx` Celery task | DEAD | `export_handler` returns before `export_olx.delay` for library keys. Only user: `tests/test_tasks.py:130-146` `ExportLibraryTestCase` |
| `tasks.py:649-654` (`is_library`, `LIBRARY_ROOT`, `import_library_from_xml`), `:691`, `:762`, `:777` (`is_course` guards), `:842-845` in `import_olx` and its validator | DEAD | `import_olx` is queued from `import_export.py:251` (404s for library keys at `:89`) and `api/views/course_import.py:158` (route uses `COURSE_ID_PATTERN`, which a two-part library key cannot match). Tests: `tests/test_utils.py:658-665` |
| `tasks.py:922-949` `copy_v1_user_roles_into_v2_library` | DEAD | No callers (`rg` over the repo finds only the definition). Left over from the pre-Ulmo migration that #38951 otherwise removed. Also the only non-auth user of `LibraryUserRole` (`tasks.py:70`) |
| `tasks.py:951-972` `delete_v1_library` + `management/commands/delete_v1_libraries.py` (92 lines) | NEEDS DECISION | Operator tool for deleting V1 libraries; useful through Xylon, arguably part of "storage". No tests. Its CSV output code is broken (`delete_v1_libraries.py:88-91` calls `writerow`/`write` on a plain file object) |
| `management/commands/import_content_library.py` (118 lines) | DEAD | See A8. No test file |
| `management/commands/export_content_library.py` (65 lines) | MUST STAY | OLX export |
| `management/commands/migrate_course_legacy_library_blocks_to_item_bank.py` (98 lines) + test | MUST STAY | Migration |
| `xmodule/modulestore/xml_importer.py:743-834` `LibraryImportManager`, `import_library_from_xml`; `xmodule/modulestore/xml.py:1018+` `LibraryXMLModuleStore` | NEEDS DECISION | Production users after the cuts above: none. Still used by tests (`test_import_export.py:444-600,1267-1320`) and would be the only way to load a V1 library fixture. "Storage" by the letter, "import" by intent |
| `git_export_utils.py:87-90,161-162` V1 `LibraryLocator` git export | NEEDS DECISION | It is an export path, so probably stays; test at `management/commands/tests/test_git_export.py:209` |
| `cms/djangoapps/contentstore/errors.py:11` `LIBRARY_ALREADY_EXIST` | Not checked | Flag for the i18n/errors sweep |

### F. Permissions and roles

| Thing | Verdict | Evidence |
|---|---|---|
| `common/djangoapps/student/roles.py:793-801` `LibraryUserRole`, `:843-851` `OrgLibraryUserRole`; `auth.py:129-132` read-only branch for `LibraryLocator` | MUST STAY until Xylon | Existing role rows decide who sees which V1 libraries in the kept listing (`views/course.py:701`) and who may export (`import_export.py:358`) and migrate. `OrgLibraryUserRole` is also used by tagging (`content_tagging/rules.py:69`). But nothing can grant `library_user` any more except Django admin |
| `openedx/core/djangoapps/content/services.py:113+` `StudioPermissionsService` and its three bindings (`utils.py:1275`, `views/preview.py:212`, `openedx/core/djangoapps/xblock/runtime/runtime.py:358-364`) | PROBABLY DEAD after section G | The only block that asks for `studio_user_permissions` is `LegacyLibraryContentBlock` (`library_content_block.py:72,235,524`), and only for sync and the picker. Not checked: third-party XBlocks. xblocks-core does not use it |
| `xmodule/modulestore/django.py:194,205` `library_updated` signal; `xmodule/modulestore/__init__.py:124,315,364-370,1399-1413`; `split.py:1681,2057,2588` | PROBABLY DEAD | No receiver in the platform (`rg "library_updated"` finds only the senders and a stale docstring at `contentstore/signals/handlers.py:1`). Not checked: plugins. Lives in modulestore, so low priority |

### G. `xmodule/library_content_block.py` (630 lines): the cut

Kept, per the brief: fields, `source_library_key`, `is_source_lib_migrated_to_v2`,
`is_ready_to_migrate_to_v2`, `upgrade_to_v2_library`, `v2_update_children_upstream_version`,
`format_block_keys_for_analytics`, `get_selected_event_prefix`, everything inherited from
`ItemBankMixin` (student view, selection, `reset_selected_children`), and enough `author_view` to
list children and show the "Update reference" action.

| Lines | Thing | Verdict | Cut |
|---|---|---|---|
| 41-60 | `ANY_CAPA_TYPE_VALUE`, `_get_human_name`, `_get_capa_types` | DEAD once `capa_type` is not editable | `capa_type` field must stay as stored data (OLX round-trip, `content_libraries/tasks.py:519`), but drop `values=_get_capa_types()` (`:103`) and the `xblock_problem.capa.responsetypes.registry` import (`:25`). `ANY_CAPA_TYPE_VALUE` is still imported by `content_libraries/tasks.py:75` until the sync task goes |
| 92 | `values_provider=lambda instance: instance.source_library_values()` | DEAD | Library picker |
| 519-534 | `source_library_values` | DEAD | Library picker. Only caller is line 92 |
| 145-157 | `get_context` (`show_deprecated_warning`, `library_url`) | NEEDS DECISION | Feeds the "You are creating content in a deprecated format" banner in `widgets/metadata-edit.html:39-63`. That banner has a bug: it tests `libraries_list_url` (`:55`), which is never in the context (`library_url` is), so the link never renders. If the settings editor stays, reword the banner; if not, both go |
| 205-218 | `non_editable_metadata_fields` | Cut | Make `source_library_id` and `capa_type` always non-editable (today only when `is_migrated_to_v2`). That removes the picker and the filter from the edit modal while keeping `max_count`, `allow_resetting_children` and `display_name`, which #38058 says must still work |
| 536-550 | `post_editor_saved` | DEAD | Auto-sync on picker/filter change |
| 243-273 | `upgrade_and_sync` handler | DEAD | "Update now" |
| 229-241 | `_validate_sync_permissions` | DEAD unless duplication keeps syncing | Used at 259 and 314 |
| 275-287 | `sync_from_library` | DEAD unless import/paste keep syncing | Callers: 263, 329, 547, `xml_importer.py:955`. See "Needs a decision" |
| 289-298 | `children_are_syncing` handler | DEAD unless duplication stays async | Polled by `library_content_edit.js:80-95` |
| 300-316, 318-330 | `studio_post_duplicate`, `studio_post_paste` | NEEDS DECISION | See A12, A13 |
| 63-68, 220-227 | `LibraryToolsUnavailable`, `get_tools` | DEAD after the above | Remaining callers would be `author_view:172` and `validate:451` |
| 369-414 | `_validate_library_version` | Cut | Keep the `is_ready_to_migrate_to_v2` branch (374-389, "Update reference", `library-block-migrate-btn`). The "out of date ... Update now" branch (390-403) and "Library is invalid ... Edit Library List" (404-413) are DEAD. `get_latest_library_version` (`library_tools.py:30-54`) goes with them |
| 436-517 | `validate` | Cut | DEAD messages: "This course does not support content libraries" (453-461), "A library has not yet been selected ... Select a Library" (463-472), "no problems ... Select another problem type" (483-493), "configured to fetch ... Edit the library configuration" (495-515). Decide whether an unmigrated, unmigratable block should show any message at all |
| 159-203 | `author_view` | Cut | Keep: the migrated shortcut (165-167), the root "view all" children listing (175-190), loading `library_content_edit.js` for the migrate button. DEAD: `are_children_syncing` (171-174, 193), the odd `'library' in root_xblock.category` branch (196-198). `library-block-author-preview-header.html` (182-186) needs a rewrite: its first half is the "You are creating content in a deprecated format" banner (lines 8-31), its second half is the kept "Showing all matching content" line |
| 597-630 | `LegacyLibrarySummary` | MUST STAY | Used by `split.py:1020-1050` `get_library_summaries`, which feeds the kept listing |

Related files:

| Thing | Verdict | Evidence |
|---|---|---|
| `xmodule/library_tools.py` (159 lines) `LegacyLibraryToolsService` | DEAD in full once section G and the three "needs decision" sync paths are settled | Methods: `get_latest_library_version` (validation only), `can_use_library_content` (via `get_tools`), `trigger_library_sync`, `trigger_duplication`, `are_children_syncing`, `list_available_libraries` (picker only; has an unused `User.objects.get` at `:155`). Bindings to remove: `xmodule/modulestore/split_mongo/runtime.py:16,80`, `cms/djangoapps/contentstore/utils.py:94,1280`, `lms/djangoapps/courseware/block_render.py:98,639`. The LMS binding is not needed for learner rendering: `student_view` never calls `get_tools` |
| `openedx/core/djangoapps/content_libraries/tasks.py:398-546` `_filter_child`, `_problem_type_filter`, `LibrarySyncChildrenTask`, `sync_from_library`, `duplicate_children`, `_sync_children`, `_copy_overrides` (about 150 lines, each marked FIXME "shouldn't be part of ... the app for v2 libraries") | DEAD with `library_tools.py` | Only callers are `library_tools.py:102,129,143`. Also drops the `ProblemBlock` and `LegacyLibraryContentBlock` imports at `tasks.py:74-75` |
| `cms/djangoapps/cms_user_tasks/signals.py:20,42-55,105` `LIBRARY_CONTENT_TASK_NAME_TEMPLATE` / `is_library_content_update` | DEAD with the sync task | Suppresses the end-of-task email for the sync task. Test: `cms_user_tasks/tests.py:228` |
| `xmodule/assets/library_content/public/js/library_content_edit.js` (96 lines) | Cut | Keep the `.library-block-migrate-btn` handler (58-76) and the iframe-refresh helper. DEAD: `.library-update-btn` handler (38-56) and the `children_are_syncing` poll (78-95) |
| `xmodule/assets/library_content/public/js/library_content_reset.js` | MUST STAY | Loaded by `ItemBankMixin.student_view` (`item_bank_block.py:327`) for V1 and V2 |
| `item_bank_block.py:331-343` `studio_view` + `webpack.builtinblocks.config.js:41-44` `LibraryContentBlockEditor` bundle | MUST STAY for now | Shared with `ItemBankBlock`; this is the settings editor the MFE opens in the legacy edit modal. The in-code TODO (`:337-340`) already questions whether the bundle is needed |
| `lms/djangoapps/course_blocks/transformers/library_content.py`, `xmodule/modulestore/inheritance.py:386-391`, `xmodule/vertical_block.py:192` | SHARED WITH LMS | Learner-side |

### H. `xmodule/library_root_xblock.py` (140 lines)

The block class must stay (it is the root of every stored V1 library, and export and migration
load it). Its Studio rendering has no remaining caller once the legacy page goes:

| Lines | Thing | Verdict |
|---|---|---|
| 54-60 | `author_view` | DEAD |
| 62-118 | `render_children` (paging, `force_render`, placeholders) | DEAD |
| 136-140 | `trigger_previews` handler | DEAD |
| 42-47 | `show_children_previews` field (user-state scope) | DEAD (only read by `library.html:38` and the code above) |
| 36-41 | `advanced_modules` field | PROBABLY DEAD. Never read for libraries (`component.py:402-404` returns before the advanced section). It is `xml_node=True`, so check OLX export/migration before removing |
| `lms/templates/studio_render_paged_children_view.html` (24 lines) | DEAD. Rendered only at `library_root_xblock.py:109`. It sits in the LMS templates folder "for historic reasons" (comment at `:108`) but the LMS does not use it |
| 120-134 | `display_org_with_default`, `display_number_with_default` | MUST STAY (`format_library_for_view`) |

### I. Legacy JS, templates and Sass with "library" in the name (list for the JS and templates passes)

| File | Loaded by | Verdict |
|---|---|---|
| `cms/static/js/factories/library.js` (30) | webpack entry `webpack.common.config.js:105`; `library.html:30`; commented-out line in `karma_cms_webpack.conf.js:28` | DEAD |
| `cms/static/js/views/library_container.js` (6) | `factories/library.js:5` | DEAD |
| `cms/static/js/views/pages/paged_container.js` (54) | `factories/library.js:4`; `spec/views/pages/container_spec.js:12,868` | DEAD |
| `cms/static/js/views/paged_container.js` (278) | the two above; `spec/views/paged_container_spec.js` (520) listed in `cms/static/cms/js/spec/main.js:273` | DEAD |
| `cms/static/js/views/paging_header.js` (134), `cms/templates/js/paging-header.underscore` (11) | `paged_container.js`, `views/assets.js`, `spec/views/paging_spec.js` | Not mine: also used by the legacy assets view. JS pass to decide |
| `cms/templates/js/mock/mock-container-paged-xblock.underscore`, `mock-paged-container-xblock.underscore` (228 each) | paged container specs | DEAD |
| `cms/static/js/views/pages/container.js:67,77,94,263,349` `isLibraryPage` branches | `category === 'library'` only on the legacy library page | DEAD branches. `isLibraryContentPage` (`:68`) is on the kept path |
| `cms/static/js/index.js` (211), `js/factories/index.js`, `js/views/utils/create_library_utils.js` (37), `cms/static/js/spec/views/pages/index_spec.js`, `cms/templates/js/mock/mock-index-page.underscore` | `cms/static/cms/js/build.js:24`; no template loads `js/factories/index` (`cms/templates/index.html` no longer exists) | DEAD. This is the old Studio home, including the V1 "New Library" form. Hand to the JS pass |
| `cms/static/js/features_jsx/studio/CourseOrLibraryListing.jsx` (95) | webpack entry `webpack.common.config.js:102`; no template references it | DEAD. Old Studio home listing |
| `cms/static/js/views/components/add_library_content.js` | `add_xblock.js:6,115` | Not V1: it is the V2 picker for the `library_v2` add button. JS pass |
| `cms/static/js/views/modals/select_v2_library_content.js`, `preview_v2_library_changes.js` | `pages/container.js:11-12` | V2. Not mine |
| `cms/templates/library-block-author-preview-header.html` (43) | `library_content_block.py:183` | Kept, needs rewrite (section G) |
| `cms/templates/js/asset-library.underscore` | assets page | Unrelated (name only) |
| `cms/static/images/large-library-icon.png`, `library-icon.svg` | Not checked | Images pass |
| `cms/static/sass/views/_container.scss:372-385` `.library-location`, `.library-id-value`; `_dashboard.scss`, `_users.scss` library rules | Not checked in detail | Sass pass |

### J. Platform tests that exist only for dead code

| File | Lines | Verdict |
|---|---|---|
| `cms/djangoapps/contentstore/views/tests/test_library.py` | 476 | DEAD in full (`library_handler`, creation permissions, `get_component_templates(library=True)`, component limits). `test_allowed_organizations_for_library` (`:444`) tests a kept helper and should move |
| `cms/djangoapps/contentstore/tests/test_libraries.py` | 1032 | Mostly DEAD: `TestLibraries` (150-510: sync, picker, filter), `TestLibraryAccess` (512-844: creation, roles, `upgrade_and_sync` permissions), `TestOverrides` (846-1032: re-sync override behaviour). The `LibraryTestCase` base (36-148) is imported by kept tests (`test_home.py:99`, `test_container_page.py:25`, `test_import_export.py:1325`, `test_tasks.py:130`), so it must be kept or moved; its `_upgrade_and_sync` helper is what creates synced fixtures |
| `xmodule/tests/test_library_tools.py` | 101 | DEAD with `library_tools.py` |
| `xmodule/tests/test_library_content.py` | 894 | Split. DEAD: `test_initial_sync_from_library` (125), `test_validation_of_course_libraries` (270), `test_validation_of_matching_blocks` (330), `test_capa_type_filtering` (387), `test_non_editable_settings` (415, rewrite). Kept: learner selection, analytics, export/import cycle, and both migration classes (739-894). All of them build fixtures with `sync_from_library`, so the fixture helper needs replacing |
| `xmodule/tests/test_library_root.py` | 88 | DEAD (tests `author_view` and paging) |
| `cms/djangoapps/contentstore/views/tests/test_block.py:1387-1470` `test_duplicate_library_content_block`; `:4537-4596` `TestLibraryXBlockInfo`; `:4598-4640` `TestLibraryXBlockCreation`; `:3258` | about 200 | DEAD (4537-4640); `:1387` follows the A12 decision |
| `cms/djangoapps/contentstore/views/tests/test_container_page.py:99-105` `test_library_page_preview_html` | 7 | DEAD. `test_library_content_preview_html` (`:107`) is kept |
| `cms/djangoapps/contentstore/views/tests/test_import_export.py:444-600` three `test_library_import*`; `:732-741`; `:1267-1320` `TestLibraryImportExport` | about 250 | Follow the `import_library_from_xml` decision. `:1150-1157` `test_export_handler_rejects_legacy_library_key` has a stale docstring (export of an existing library now streams a tarball; the 404 is only because the library does not exist). `test_library_export` (`:1090`) is kept |
| `cms/djangoapps/contentstore/tests/test_tasks.py:130-146` `ExportLibraryTestCase` | 17 | DEAD (tests the unreachable Celery branch) |
| `cms/djangoapps/contentstore/tests/test_utils.py:658-665` `test_with_library_locator` | 8 | DEAD |
| `cms/djangoapps/contentstore/views/tests/test_helpers.py:62` library branch of `xblock_studio_url` test | few | DEAD |
| `cms/djangoapps/contentstore/views/tests/test_clipboard_paste.py:595-689` `ClipboardPasteFromV1LibraryTestCase` | 95 | Follows the A13 decision |
| `xmodule/modulestore/tests/test_xml_importer.py:263-400` `UpdateAndImportBlockLibraryContentTest` | 137 | Follows the A14 decision |
| `cms/djangoapps/contentstore/rest_api/v1/views/tests/test_home.py:43` (`libraries_v1_enabled` in expected payload) | 1 | With the schema change |
| `cms/djangoapps/cms_user_tasks/tests.py:228` | few | With the sync task |

### K. frontend-app-authoring

**Kept and working** (do not delete):

* Migration wizard: `src/legacy-libraries-migration/` (7 files), route `src/index.jsx:81`
  (`/libraries-v1/migrate`).
* Legacy listing inside the wizard, with Export: `src/studio-home/tabs-section/libraries-tab/index.tsx`
  (`LibrariesList`, used at `LegacyLibMigrationPage.tsx:193`), `useLibrariesV1Data`
  (`src/studio-home/data/apiHooks.ts:25`), `getStudioHomeLibraries` and `getLibraryV1ExportUrl`
  (`src/studio-home/data/api.ts:76,81`), `ExportButton` (`src/studio-home/card-item/index.tsx:124-143`).
* Entry point: `WelcomeLibrariesV2Alert` on the Libraries tab
  (`src/studio-home/tabs-section/libraries-v2-tab/WelcomeLibrariesV2Alert.tsx:22-56`).
* Converting blocks: `src/course-libraries/LegacyLibContentBlockAlert.tsx` (used by
  `CourseLibraries.tsx:267` and `CourseOutline.tsx:232`) and its API in
  `src/course-libraries/data/api.ts:10-124`, `apiHooks.ts:49-135`.
* Unit page for existing blocks: `isUnitLegacyLibraryType` / `isProblemBankType`
  (`src/course-unit/hooks.tsx:81-90`), `CourseUnit.tsx:408`, the Edit button in
  `header-navigations/HeaderNavigations.tsx:104-118`, `header-title/HeaderTitle.tsx:54`,
  `generic/configure-modal/ConfigureModal.tsx:291`, `UnitTab.tsx:190`,
  `search-modal/SearchResult.tsx:44,85`. The "Update reference" button itself is rendered by the
  platform inside the iframe.

**Dangling:**

| Thing | Verdict | Evidence |
|---|---|---|
| `src/editors/data/services/cms/urls.ts:10-12` `libraryV1` and `:24-28` the V1 branch of `returnUrl` | DEAD | Returns to `${studio}/library/<key>`, the page being removed. The only way into the editors with a `library-v1:` context was that page. Test: `urls.test.ts:100` |
| `src/editors/data/redux/app/selectors.ts:54-56` V1 branch of `isLibrary` | DEAD | Same reason |
| `src/editors/sharedComponents/ErrorBoundary/ErrorPage.jsx:27-28,44` `outlineType = 'library'` | DEAD | Builds a link to `${studio}/library/<key>` |
| `src/editors/sharedComponents/TinyMceWidget/index.tsx:106` disables image upload for V1 keys | DEAD | |
| `src/generic/key-utils.ts:85-87` `isLibraryV1Key` (+ `key-utils.test.ts:116-131`) | DEAD after the four above | No other users |
| `src/studio-home/tabs-section/libraries-tab/MigrateLegacyLibrariesAlert.tsx` (29 lines) | DEAD | Rendered only when `!hideMigationAlert` (`libraries-tab/index.tsx:290`); the only caller always passes `hideMigationAlert` (`LegacyLibMigrationPage.tsx:196`). Its `navigate('migrate')` is relative to the removed `/libraries-v1` page. Remove the prop too |
| `libraries-tab/index.tsx:337-342` non-select `CardList` branch and `inSelectMode` plumbing | DEAD | `handleCheck` is always passed. In that branch the card title would link to `url`, the legacy page (`card-item/index.tsx:272-276`) |
| `src/studio-home/card-item/index.tsx:236-245` `url` variant of `Props` and `:272-276` `new URL(url, STUDIO_BASE_URL)` for libraries | Dangling link | Comment says "If we might be redirecting to the legacy Studio view". For V1 cards the title is never a link today because select mode makes it read-only; `url` is still needed only to satisfy the type. Clean up with the platform `url` field |
| `src/studio-home/data/api.ts:61` `LibraryV1Data.url`, `:64` `canEdit` | DEAD fields | `canEdit` is never read (`rg "canEdit" src/studio-home src/legacy-libraries-migration`: no reads) |
| `src/studio-home/data/slice.ts:36` `libraryLoadingStatus`, `:55` `libraries`, `:56` `librariesV1Enabled`, `:96-99,115` `fetchLibraryDataSuccess` | DEAD | No dispatcher or reader (`rg "fetchLibraryDataSuccess\|libraryLoadingStatus\|librariesV1Enabled" src` finds only the slice, `slice.test.js:11` and mocks: `factories/mockApiResponses.tsx:12,34`, `__mocks__/studioHomeMock.ts:67`) |
| `src/studio-home/tabs-section/messages.ts:24-27` `legacyLibrariesTabTitle`; `:70-77` `alertDescriptionV1` | DEAD | First has no users; second only in the dead alert. Text says "In the Willow release, legacy libraries will no longer be supported", now stale |
| `src/generic/block-type-utils/constants.ts:27,53,79` `COMPONENT_TYPES.library` and its icon and style entries | DEAD | The `library` add-button type was removed by #38930/#3180; no other users (`rg "COMPONENT_TYPES.library\b" src`) |
| `src/constants.ts:62,66` `COURSE_BLOCK_NAMES.libraryContent` and `.legacyLibraryContent` | Duplicate | Same id `library_content` under two names, which is why `hooks.tsx:81-90` tests the same thing twice. Merge |
| `src/course-outline/data/api.ts:61-64` `courseLegacyLibraryContentBlocks`, `courseLegacyLibraryContentTaskStatus`; `src/course-outline/data/queryKeys.ts:51-60` | DEAD duplicates | The live copies are in `src/course-libraries/data/`. No users of the outline copies |
| `src/help-urls/data/api.ts:13,18,25,34` `contentLibraries`, `exportLibrary`, `importLibrary`, `teamLibrary` (+ `__mocks__/helpUrls.js`) | DEAD | Typed but never read |
| `src/course-unit/add-component/AddComponent.tsx:189-212`, `unit-sidebar/AddSidebar.tsx` advanced branch | Reaches dead feature | Not dead code, but it is how A10 creates a `library_content` block. Fix belongs on the platform |
| `src/course-libraries/LegacyLibContentBlockAlert.tsx:32` docs link `migrate_legacy_libraries.html#id8` | Fragile | Auto-generated anchor; check against docs.openedx.org#1547 |

## Must stay

* **Storage**: `LibraryLocator` / `LibraryUsageLocator` handling in `xmodule/modulestore/**`,
  `common/djangoapps/split_modulestore_django`, `LibraryRoot` as a class, `LegacyLibrarySummary`,
  `get_library`, `get_libraries`, `get_library_summaries`, `copy_from_template` and
  `get_block_original_usage` (the latter two are also needed by migration and analytics:
  `library_content_block.py:348,561`).
* **Learner rendering**: `ItemBankMixin` (all of `xmodule/item_bank_block.py`),
  `library_content_reset.js`, the `library_content` entry point (`pyproject.toml:453`), the LMS
  transformers, and the `LibraryLocator` guards in LMS/shared signal handlers
  (`block_structure/signals.py:26`, `course_apps/tasks.py:23`, `learning_sequences/api/outlines.py:80`,
  `discussion/signals/handlers.py:37`).
* **Migration**: all of `cms/djangoapps/modulestore_migrator` (it imports nothing from
  `contentstore` views or `library_tools`), `api/modulestore_migrator/` route (`cms/urls.py:148`),
  `CourseLegacyLibraryContentMigratorView` (`contentstore/api/views/course_validation.py:363-410`),
  `get_ready_to_migrate_legacy_library_content_blocks` (`api/views/utils.py:173`),
  `migrate_course_legacy_library_blocks_to_item_bank` task (`tasks.py:2139-2210`) and command,
  `upgrade_to_v2_library`, `v2_update_children_upstream_version`, `is_migrated_to_v2`, the
  `library-block-migrate-btn` validation message and its JS handler, and the
  `is_library_import_task` / `is_legacy_library_content_reference_update` email filters
  (`cms_user_tasks/signals.py:21-22,57-75`).
* **Listing**: `HomePageLibrariesView`, `get_library_context` (JSON part), `_accessible_libraries_iter`,
  `format_library_for_view`, `LibraryViewSerializer`, `LibraryTabSerializer`.
* **Export**: `export_handler` library branch, `create_export_tarball`, `export_library_to_xml`,
  `LibraryExportManager`, `export_content_library` command.
* **Access checks**: `has_studio_read_access` / `get_user_permissions` for `LibraryLocator`,
  `LibraryUserRole`, `OrgLibraryUserRole`.
* **Existing-block editing in the MFE**: `ItemBankMixin.studio_view`, `widgets/metadata-edit.html`,
  the `LibraryContentBlockEditor` webpack bundle, `container_chromeless.html` for the "view all"
  children page.

## Needs a decision

1. **Do duplicate, copy/paste and course import of an unmigrated `library_content` block still
   pull children from the V1 library?** (A12 to A14.) These are the only reasons to keep
   `sync_from_library`, `trigger_duplication`, `LibrarySyncChildrenTask` and most of
   `library_tools.py`. Options: (a) keep until Xylon, which keeps about 450 lines and their tests
   alive; (b) copy the block with its existing children and no re-sync (duplicate and paste would
   then fall through to the generic child-copy path, which loses the V1 "original usage" link that
   migration relies on at `library_content_block.py:348`, so that needs checking); (c) refuse to
   duplicate or paste unmigrated blocks. Course import is the hard one: re-importing a course
   export onto another instance currently re-links to a same-keyed V1 library if present.
2. **`libraries_v1_enabled` / `DISABLE_LEGACY_LIBRARIES`**: keep as the operator switch that hides
   the legacy listing (and so the migration UI), or remove and always list. #38687 proposed
   hardcoding the API field to `False`, which would be wrong for the listing gate.
3. **Home API schema**: drop `libraries`, `libraries_enabled`, `libraries_v1_enabled`,
   `show_new_library_button`, `split_studio_home` and the per-library `url` now, or leave them to
   the FC-0118 deprecation (#39263, #39128)? At minimum `url` has to stop reversing
   `library_handler`.
4. **`delete_v1_libraries` command and `delete_v1_library` task**: keep as an operator tool
   through Xylon (and fix the CSV output), or drop.
5. **`import_library_from_xml`, `LibraryImportManager`, `LibraryXMLModuleStore`**: delete with
   the import command, or keep until Xylon as the only way to load V1 library OLX (tests use it
   for fixtures).
6. **Validation messages on an unmigrated block whose source library has not been migrated**:
   today the author is told to "Update now", "Select a Library" or "Edit the library
   configuration". After the cut there is nothing to tell them except "migrate the source
   library". Decide the wording, or show nothing.
7. **Settings editor banner** ("You are creating content in a deprecated format", shown when
   editing an existing block): reword, fix the `libraries_list_url` bug, or remove.
8. **V1 git export** (`git_export_utils.py:161-162`): assumed kept as "OLX export"; confirm.
9. **Reading V1 library blocks through `/xblock/` handlers** (A6 read side): no caller found;
   confirm nothing external (for example a support tool) depends on it before adding a guard.

## Breadcrumbs

* `get_library_context` has its flag inverted relative to its name: the REST callers get the
  non-JSON branch. Collapsing it to "return the list" also removes a write-on-GET.
* `ItemBankMixin.studio_view` adds the `LibraryContentBlockEditor` bundle (`xmodule.js` +
  `vertical/edit.js`) and shims `VerticalDescriptor`; the TODO at `item_bank_block.py:337-340`
  suspects it is unnecessary. If so, one webpack entry and the shim go.
* `ItemBankMixin.resources_dir = 'assets/library_content'` (`item_bank_block.py:58`) and the JS
  global `LibraryContentReset` keep the V1 name on the shared, permanent path. Renaming to
  `item_bank` would make the eventual V1 deletion a clean directory removal.
* `utils.py:2086-2112` computes `is_collapsible` and `is_fullwidth_content` from the
  `LIBRARY_BLOCK_TYPES` setting; a literal category check would do.
* `studio_xblock_wrapper.html` carries `show_preview`, `is_course` and placeholder logic that
  only the V1 library page used; the kept embed path always has `show_preview=True` and
  `is_course=True`.
* `cms/static/js/views/pages/container.js` still special-cases `isLibraryPage`; removing it
  simplifies the publish/visibility subview setup at `:77-100`.
* The sync tasks live in `openedx/core/djangoapps/content_libraries/tasks.py` and make the V2
  app import `xmodule.library_content_block` and `xmodule.capa_block`; deleting them removes that
  coupling.
* The MFE's `LibrariesList` lives under `studio-home/tabs-section/libraries-tab/` although the
  tab is gone; it could move into `legacy-libraries-migration/` so the whole V1 surface is one
  directory to delete after Xylon.
* Not finished: I did not trace translations (`conf/locale`), `docs/cms-openapi.yaml` regeneration,
  Sass rules for `.view-library`, or third-party XBlocks that might use `studio_user_permissions`
  or `library_tools`. I did not run anything, so A7's failure mode and the A10 regression are from
  reading code, not from reproducing them.
* Tripped over, other areas: `cms/templates/export.html` and `import.html` still exist although
  both handlers now redirect to the MFE (templates pass); `cms/static/js/index.js` and
  `CourseOrLibraryListing.jsx` are the old Studio home with no template (JS pass); the MFE route
  `/legacy/preview-changes/:usageKey` (`src/index.jsx`) was built for the legacy Django unit page
  that #38985 removes (unit-page pass should check whether `preview_v2_library_changes.js` still
  opens it from inside the embed).
