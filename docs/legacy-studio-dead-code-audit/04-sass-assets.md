# 04: Studio Sass/CSS, images, fonts and the Sass build

Scope: `cms/static/sass/**`, `cms/static/images`, `cms/static/fonts`, the Sass build, the CMS
stylesheet settings, and the CMS-facing parts of `common/static/{sass,css,fonts,images}`.
Repo: `openedx-platform` at `kdmccormick/legacy-studio-cleanup` (2f56e780d2f). Nothing was built
or run; all claims come from reading and `rg`.

## Summary

* `cms/static/sass` is 18,816 lines in 69 files. About 6,100 lines (33%) are in whole files that
  no kept page uses, and roughly another 1,650 lines are dead blocks inside files that must stay.
* Three kept consumers load Studio CSS: `container_chromeless.html` (unit embed),
  `container_editor.html` (block edit iframe), `base.html` (404/500/error pages), plus one outside
  `cms/`: `common/templates/xblock_v2/xblock_iframe.html:119-120` (the V2 library block iframe),
  which hard-codes `/static/studio/css/studio-main-v1.css` and
  `/static/studio/css/course-unit-mfe-iframe-bundle.css`. Those two file names are a URL contract.
* `course-unit-mfe-iframe-bundle.scss` is NOT a slimmed entry point. It does
  `@import 'build-v1'` (line 5), so its CSS is a complete second copy of `studio-main-v1.css`
  plus about 1,200 lines of overrides. Both iframe templates load both files, so every iframe
  downloads and applies the whole Studio stylesheet twice.
* Eight `views/_*.scss` partials are scoped under a body class that no template emits any more
  (`.view-dashboard`, `.view-outline`, `.view-uploads`, `.view-updates`, `.view-static-pages`,
  `.view-team`, `.view-export`, `.view-import`): 3,662 lines, DEAD. Two more
  (`_course-create.scss`, `_export-git.scss`, 233 lines) die with their templates.
* The whole `cms/static/sass/bootstrap/` tree except `_variables.scss` (9 files, 1,554 lines)
  compiles to `css/bootstrap/studio-main.css`, which only DEBUG-only reference templates and an
  unused-in-CMS standalone fragment template load. PROBABLY DEAD.
* 28 of 51 files in `cms/static/images` (144 KB) have no reference on the kept path; 24 of them
  have no reference anywhere.
* The CMS `PIPELINE['STYLESHEETS']` group `style-xmodule-annotations` (`cms/envs/common.py:577-593`)
  lists 12 files that do not exist in the repo and no template uses the group. DEAD.
* `common/static/sass/_builtin-block-variables.scss` MUST STAY despite its name: the extracted
  blocks in xblocks-core consume its CSS custom properties (`var(--baseline)` 490 times, etc.).
* RTL: the hand-written `studio-main-v1-rtl.scss` has drifted from the LTR entry, and the iframe
  bundle has no RTL pipeline group, so in the embed iframe an LTR copy of everything is loaded
  after the RTL main sheet. RTL in the kept iframes is probably already broken (not tested).

## Findings

### 1. Which templates load which stylesheets

| Template | Kept? | Stylesheets |
|---|---|---|
| `cms/templates/container_chromeless.html:78-88,100` | MUST STAY (unit embed) | `style-vendor`, `style-vendor-tinymce-content`, `style-vendor-tinymce-skin`, `style-main-v1`, then `course-unit-mfe-iframe-bundle`, plus `js/vendor/timepicker/jquery.timepicker.css` |
| `cms/templates/container_editor.html:57-66,80-85` | MUST STAY (block edit) | same groups, but bundle is loaded BEFORE `style-main-v1`; plus timepicker CSS and per-block CSS URL resources |
| `cms/templates/base.html:73-81` (inherited by `404.html`, `500.html`, `error.html`) | MUST STAY | three vendor groups + `style-main-v1` |
| `common/templates/xblock_v2/xblock_iframe.html:117-120` | kept (V2 library block iframe; not Studio-rendered legacy) | `css/vendor/normalize.css`, `css/vendor/hint.css`, `studio-main-v1.css`, `course-unit-mfe-iframe-bundle.css`, by literal unhashed URL, always LTR |
| `cms/templates/fragments/standalone-page-bootstrap.html:6`, `cms/templates/ux/reference/index.html:2`, `ux/reference/bootstrap/course-settings.html:6` | not kept | `css/bootstrap/studio-main.css` |

`<%static:css group=...>` (`common/djangoapps/pipeline_mako/templates/static_content.html:50-53`)
swaps in `<group>-rtl` when the language is bidi and that group exists in
`PIPELINE['STYLESHEETS']`. Only `style-main-v1-rtl` exists; there is no
`course-unit-mfe-iframe-bundle-rtl` group.

`uses_bootstrap` (`base.html:77`, `container_chromeless.html:82`, `container_editor.html:62`) is
never set true by any CMS view. Searched `uses_bootstrap` repo-wide: setters are LMS views,
`openedx/core/djangoapps/debug/views.py:31` (DEBUG-only) and
`openedx/core/djangoapps/plugin_api/views.py:87` (`EdxFragmentView`, no subclass is routed in
`cms/urls.py`). The `% if uses_bootstrap:` branch in the three kept templates is DEAD.

### 2. Sass entry points

| Entry point | Lines | Output | Verdict | Evidence |
|---|---|---|---|---|
| `cms/static/sass/studio-main-v1.scss` | 35 | `css/studio-main-v1.css` | MUST STAY | PIPELINE `style-main-v1` (`cms/envs/common.py:565`); all kept templates |
| `cms/static/sass/studio-main-v1-rtl.scss` | 19 | `css/studio-main-v1-rtl.css` | MUST STAY (see Needs a decision) | PIPELINE `style-main-v1-rtl` (`cms/envs/common.py:571`), auto-selected for bidi languages |
| `cms/static/sass/course-unit-mfe-iframe-bundle.scss` | 1,212 | `css/course-unit-mfe-iframe-bundle.css` | MUST STAY | PIPELINE group (`cms/envs/common.py:594`); both iframe templates; `xblock_iframe.html:120` |
| `cms/static/sass/bootstrap/studio-main.scss` | 24 | `css/bootstrap/studio-main.css` | PROBABLY DEAD | only loaded by the three non-kept templates above; not in PIPELINE. Unchecked: an out-of-tree plugin calling `EdxFragmentView.render_standalone_response` inside Studio |
| (generated) `css/course-unit-mfe-iframe-bundle-rtl.css`, `css/bootstrap/studio-main-rtl.css` | n/a | made by `rtlcss` in `scripts/compile_sass.py` ("Generating missing right-to-left CSS") | DEAD output | no template, setting or JS references either name (searched `iframe-bundle-rtl`, `studio-main-rtl`) |

### 3. Whole partials that are dead

Method: for each partial I extracted every class/id it styles and matched them against a "kept
corpus": the 60-odd CMS JS modules reachable from the webpack entries the kept templates load
(`js/factories/container`, `context_course`, `xblock_validation`, `tag_count`, `js/sock`,
`js/factories/base`, `js/views/modals/edit_xblock`), the kept Mako templates
(`container_chromeless.html`, `container_editor.html`, `studio_xblock_wrapper.html`, `base.html`
and `widgets/*`, `404/500/error.html`, `html_error.html`, `component.html`,
`visibility_editor.html`, `structured_tags_block.html`), and the underscore templates in
`CONTAINER_TEMPLATES` (`cms/djangoapps/contentstore/views/component.py:68-75`) plus
`metadata-*`, `video/**`, `xblock-validation-messages`, `tag-count`, `move-xblock-*`. Classes
sampled per partial are listed.

| Partial | Lines | Verdict | Evidence |
|---|---|---|---|
| `views/_dashboard.scss` | 736 | DEAD | entire file under `.view-dashboard` (line 4). No template or JS emits `view-dashboard` (searched `cms`, `common`, `openedx`, `xmodule`). Sampled `.wrapper-create-course`, `.list-courses`, `.courses-tab`, `.status-creationrights`: no hits |
| `views/_outline.scss` | 864 | DEAD | entire file under `.view-outline` (line 69); lines 1-68 are three `%outline-item-*` placeholders used only in this file. Sampled `.outline-section`, `.highlights-button`, `.bulkpublish-section-modal`, `.status-release`: only hits are in non-kept `course_outline*.js` and outline underscore templates |
| `views/_assets.scss` | 590 | DEAD | under `.view-uploads`. Sampled `.assets-library`, `.choose-file-button`, `.lock-checkbox`: no kept hits |
| `views/_static-pages.scss` | 418 | DEAD | under `.view-static-pages` and `.edit-static-page`; neither class is emitted anywhere. Sampled `.course-nav-item`, `.static-page-item`, `.toggle-checkbox` |
| `views/_updates.scss` | 250 | DEAD | `.view-updates`, `.course-updates`, `.course-handouts`, `.edit-handouts-form`: only hits are non-kept `course_info_*.js` and `course_info_*.underscore` |
| `views/_users.scss` | 228 | DEAD | under `.view-team`. Sampled `.user-list`, `.flag-role-admin`, `.wrapper-create-user`: only `team-member.underscore` (not kept). Its `%ui-badge` extend is the only user of that placeholder in `elements/_icons.scss:24` |
| `views/_export.scss` | 277 | DEAD | under `.view-export`; only `cms/templates/export.html:18` emits it and no view renders `export.html` (`export_handler` redirects to the MFE, `views/import_export.py:383`) |
| `views/_import.scss` | 299 | DEAD | under `.view-import`; only `import.html:17` (never rendered, `import_export.py:106` redirects) and `js/features/import/factories/import.js` |
| `views/_course-create.scss` | 136 | PROBABLY DEAD | under `.view-course-create`; only `course-create-rerun.html:11`, still rendered by `views/course.py:374` (`course_rerun_handler`). Dies with that page (dead by decree; another pass owns the view) |
| `views/_export-git.scss` | 97 | NEEDS DECISION | under `.view-export-git`; `export_git.html:10` is still rendered by `views/export_git.py:52`. See Needs a decision |
| `elements/_uploaded-assets.scss` | 189 | DEAD | whole file under `.wrapper-assets`; no kept hit (assets/video-upload pages). Sampled `.assets-table`, `.thumb-col`, `.video-row` |
| `elements/_pagination.scss` | 130 | PROBABLY DEAD | only defines `%pagination`, extended by `_uploaded-assets.scss:32` (dead) and `_xblocks.scss:229,235` (`.container-paging-header/footer`, the paged legacy-library container; only used via `xmodule/library_root_xblock.py` paging on the legacy library page). Remove together with those two `@extend`s |
| `elements/_system-help.scss` | 288 | PROBABLY DEAD | `.content .introduction`, `.notice-incontext/-workflow/-instruction/-create/-confirmation`, `.bit`. On the kept path `bit` appears only in `publish-xblock.underscore` (sidebar that the chromeless page never mounts, see 4). Still used by `export_git.html:26` and `course-create-rerun.html:53,129`, so it goes when those go |
| `elements/_drawer.scss` | 50 | PROBABLY DEAD | `.drawer`, `.drawer-cover`, `.picker`. `tagging_drawer_utils.js:25-26` needs `#manage-tags-drawer` / `.drawer-cover` in the page; no kept template contains them (searched `manage-tags-drawer`, `drawer-cover`, `picker-cover`). In iframe mode tagging and the library picker are delegated to the MFE via `postMessage` (`select_v2_library_content.js:83`) |
| `contexts/_ie.scss` | 17 | PROBABLY DEAD | only `.lte9` rules; class is set by IE9 conditional comments (`base.html:25`, `container_chromeless.html:31`) |
| `_config.scss` | 7 | DEAD | comments only; not imported by anything |
| `_developer.scss` | 10 | DEAD (harmless) | comments only; imported at `_build-v1.scss:84` |
| `README.txt` | 3 | DEAD | describes a Ruby `sass --watch` flow with a `bourbon.rb` that no longer exists |
| `bootstrap/_base.scss`, `_components.scss`, `_footer.scss`, `_header.scss`, `_layouts.scss`, `_legacy.scss`, `_mixins.scss`, `_navigation.scss`, `studio-main.scss` | 1,554 (9 files) | PROBABLY DEAD | imported only by `bootstrap/studio-main.scss`; see entry-point table. `bootstrap/_variables.scss` (70 lines) is NOT dead: `_build.scss:7` imports it |

Totals: views 3,895 lines / 10 files (3,662 clear-cut); elements + misc 691 lines / 7 files;
bootstrap 1,554 lines / 9 files. About 6,140 lines in 26 files (plus README).

Things that must change with them: the `@import` lines in `_build-v1.scss` (56-76, 80, 84) and
the two `%pagination` extends in `elements/_xblocks.scss:228-237`. I checked that none of these
partials defines a mixin, variable, placeholder or keyframe used by a kept partial (the only
cross-file ones are `%pagination` and `%ui-badge`, both covered above), and that no kept partial
`@extend`s a class defined in them (`.ui-col-wide/.ui-col-narrow` are extended BY the dead views
and defined in the shared `common/static/sass/_mixins.scss`).

### 4. Dead blocks inside partials that must stay (PROBABLY DEAD, line ranges approximate)

| Where | Lines | What | Evidence |
|---|---|---|---|
| `elements/_modules.scss:446-996` | ~550 | course outline: `.outline-content`, `%outline-item-status`, `%outline-complex-item`, `%outline-simple-item`, `.outline-complex`, `.outline-simple` | `outline-(complex|simple|section|subsection|unit)` and `outline-content` have no hit in the kept corpus |
| `elements/_modal-window.scss:756-1070` and `:490-497` | ~320 | `.course-outline-modal`, `.wrapper-modal-window-bulkpublish-*`, `.edit-discussion`, `.edit-unit-access`, `.edit-staff-lock`, `.summary-configuration`, `.assetupload-modal`, settings tabs, subsection share link | none of these classes on the kept path; they belong to `course_outline_modals.js` and its underscore templates |
| `views/_container.scss:27-82` and `:119-449` | ~390 | `.wrapper-mast` page header and `.content-supplementary` publishing sidebar (`.bit-publishing`, `.wrapper-pub-actions`, `.unit-location`, `.wrapper-unit-id`, `.unit-tags`) | `pages/container.js:88-124` mounts these subviews on `.container-message`, `.container-access`, `#publish-unit`, `#publish-history`, `.unit-tags`, `.unit-location`; `container_chromeless.html` has none of those elements. Unchecked: whether the JS pass keeps or removes those subviews |
| `elements/_layout.scss:7-168` | ~160 | `.wrapper-mast` / `.mast` page header | `mast` has no hit in the kept corpus (404/500 use a plain `<header>`) |
| `views/_account.scss` (most of 273) | ~200 | sign-in/sign-up form styling under `.view-signup, .view-signin` | only `.view-util` is emitted (404/500); `registration/activation_*.html` use `view-activation`. The shared `.wrapper-content`/`.content` block at the top is what 404/500 use |
| `elements/_header.scss` | part of 389 | `.nav-course-*`, `.nav-library-settings*`, and `.view-outline/.view-uploads/...` current-page markers | body classes are gone; course nav in `widgets/header.html` only renders with a `context_course`, which error pages do not have. Depends on what the template pass does to `widgets/header.html` |
| `elements/_xblocks.scss:~205-237` | ~35 | `.container-paging-header/-footer` | legacy library paged container only |
| `elements/_forms.scss:447-end` | ~45 | "Grandfathered" `input.search` | no `input.search` / `class="search"` in kept templates or JS |
| `_shame.scss:7-44`, `:71-81`, `:103-108` | ~55 | `.view-dashboard`, `.outline-section`, cheatsheet, `.mast` | body class / markup gone |
| `elements/_navigation.scss:208-254` | ~45 | `.jump-nav` | no hit anywhere |
| `_base.scss` | scattered | `.new-unit-item`, `.new-subsection-item`, `.new-policy-item`, `.wrapper-mast`-related rules | no hits anywhere in repo corpus |

### 5. Images (`cms/static/images`, 51 files)

| Files | Count | Verdict | Evidence |
|---|---|---|---|
| `choice-example.png`, `string-example.png`, `header-example.png`, `multi-example.png`, `select-example.png`, `number-example.png`, `explanation-example.png` | 7 | DEAD | no reference by name or stem in platform, MFE `src`, or xblocks-core (old problem-editor cheatsheet) |
| `cms-editor_{heading,explanation,radio,number,dropdown,checkbox,text}.{png,svg}` | 14 | DEAD | `cms-editor_` has no hit anywhere |
| `spinner-on-grey.gif`, `preview-lms-staticpages.png`, `large-html-icon.png` | 3 | DEAD | no hit; `.large-html-icon` uses `large-text-icon.png` (`assets/_graphics.scss:32`) |
| `bg-micro-stripes.png` | 1 | DEAD | only `views/_assets.scss:320` and `elements/_uploaded-assets.scss:111` (both dead) |
| `subsection-embed.svg`, `subsection-full-page.svg` | 2 | DEAD | only `embed-link-share-link-editor.underscore` and `full-page-share-link-editor.underscore` (course outline share modal, not kept) |
| `search-icon.png` | 1 | PROBABLY DEAD | only `elements/_forms.scss:455` (`input.search`, dead block). LMS Sass mentions the same file name but resolves it under LMS static |
| `large-{advanced,discussion,text,drag-and-drop-v2,problem,video,openassessment,library,library_v2,itembank}-icon.png` | 10 | NEEDS DECISION | referenced by `assets/_graphics.scss`, but the iframe bundle overrides `.large-template-icon` with `background: $primary-base` + an SVG `mask` (`course-unit-mfe-iframe-bundle.scss:1145-1154`), so in the kept iframes the PNGs should never paint. They are still used on the legacy `library.html` page. If that page goes, delete these and the `.large-*-icon` rules (44 KB) |
| `pencil-icon.svg`; `{library,library_v2,itembank,advanced,text,openassessment,problem,video,drag-and-drop-v2}-icon.svg` | 10 | MUST STAY | `course-unit-mfe-iframe-bundle.scss:701,756,1152` via `$template-icon-map` (`partials/cms/theme/_variables-v1.scss:330-341`) |
| `drag-handles.png` | 1 | MUST STAY | `elements/_controls.scss:393,398`, `assets/_graphics.scss:10`; `studio_xblock_wrapper.html:255` emits `.drag-handle` |
| `studio-logo.png` | 1 | MUST STAY | `widgets/header.html` (404/500); themes override it (`themes/red-theme/cms/static/images/studio-logo.png`) |
| `video-images/default_video_image.png` | 1 | MUST STAY | `cms/envs/common.py` `VIDEO_IMAGE_DEFAULT_FILENAME`, video REST API |

Dead set: 28 files, 144 KB (27 clear-cut + `search-icon.png`).

### 6. Fonts

| Files | Verdict | Evidence |
|---|---|---|
| `cms/static/fonts/OpenSans/*` (24 files) | MUST STAY | `@font-face` in `assets/_fonts.scss` (imported at `_build-v1.scss:28`); Open Sans is the Studio body font |
| `cms/static/fonts/CreativeCommons/cc.{eot,svg,ttf,woff}` | MUST STAY | `elements/_creative-commons.scss`; `.icon-cc*` used by `js/views/license.js` and `license-selector.underscore` (video block license editor in the edit modal) |
| `common/static/fonts/OpenSans/*` | SHARED WITH LMS | duplicate of the CMS copy (ttf/woff identical, woff2 differ). See Breadcrumbs |
| `common/static/fonts/vendor/fontawesome-*` | SHARED WITH LMS | `css/vendor/font-awesome.css` in both LMS and CMS `style-vendor` |

### 7. Build, settings, theming

* `scripts/compile_sass.py:353-365` compiles every non-underscore `.scss` under
  `cms/static/sass` into `cms/static/css`, with include paths `common/static`,
  `common/static/sass`, `node_modules/@edx`, `node_modules`, `lms/static/sass/partials`,
  `cms/static/sass/partials`, `cms/static/sass`. Entry points are discovered by walking the
  directory, so deleting `bootstrap/studio-main.scss` needs no build change. MUST STAY.
* `package.json:11-15` (`compile-sass`, `compile-sass-dev`, `watch-sass`) and
  `scripts/watch_sass.sh`: SHARED WITH LMS.
* Webpack has no CMS CSS entries. The only `.scss` rule is in `webpack.dev.config.js:32` for
  Paragon / font-awesome. Nothing to remove here for Sass.
* `cms/envs/common.py:537-599` `PIPELINE['STYLESHEETS']`:
  * `style-vendor`, `style-vendor-tinymce-content`, `style-vendor-tinymce-skin`, `style-main-v1`,
    `style-main-v1-rtl`, `course-unit-mfe-iframe-bundle`: MUST STAY (loaded by kept templates).
  * `style-xmodule-annotations` (lines 577-593): DEAD. No template uses the group (searched
    `style-xmodule-annotations` repo-wide: only this definition), and `common/static/css/vendor/ova/`
    and `common/static/js/vendor/ova/` do not exist.
  * Inside `style-vendor`, `js/vendor/markitup/skins/simple/style.css` and
    `js/vendor/markitup/sets/wiki/style.css` (lines 546-547): PROBABLY DEAD in CMS. No CMS JS or
    template uses markItUp (only the `jquery.markitup` path in `require-config.js`); the files
    themselves are SHARED WITH LMS (wiki editor). Unchecked: an XBlock relying on Studio
    providing markItUp CSS.
  * `css/vendor/html5-input-polyfills/number-polyfill.css` (line 542): MUST STAY,
    `js/views/metadata.js:211` calls `inputNumber()` in the metadata editor.
* Theming hooks for CMS (`compile_sass.py:406-432`): a theme's
  `cms/static/sass/partials/` is put ahead of the repo's on the include path, and a theme's own
  `cms/static/sass/*.scss` entry points are compiled over the default output. In practice the
  overridable files are `partials/cms/theme/_variables.scss`, `_variables-v1.scss` and
  `_extras.scss` (see `themes/red-theme`, `themes/dark-theme`, `themes/edge.edx.org`). Themes
  cannot override `views/*` or `elements/*` (not under `partials/`), so deleting dead partials is
  safe for themes unless a theme ships its own entry point that imports them by name (did not
  check Tutor Indigo or other out-of-tree themes).

### 8. `common/static` non-JS assets as used by CMS

| Thing | Verdict | Evidence |
|---|---|---|
| `common/static/sass/_builtin-block-variables.scss` (119 lines) | MUST STAY | imported by `studio-main-v1.scss:22`, `course-unit-mfe-iframe-bundle.scss:1`, `lms/static/sass/_variables.scss:3`. Emits `:root { --baseline: ...; }` etc. xblocks-core CSS uses these (`var(--baseline` 490 hits, `--forum-*`, `--white`, ...). Finding: extracted blocks depend on CSS variables that only platform Sass defines |
| `common/static/sass/_mixins.scss`, `_mixins-inherited.scss`, `edx-pattern-library-shims/**`, `bourbon/**`, `neat/**` | SHARED WITH LMS | symlinked into `cms/static/sass`; LMS imports all of them. CMS itself imports `neat` only at `course-unit-mfe-iframe-bundle.scss:3` and uses none of it (see Breadcrumbs) |
| `common/static/sass/assets/_anims.scss` (162 lines) | NEEDS DECISION (not Studio) | `@import 'assets/anims'` at `_build-v1.scss:30` resolves to CMS's own `cms/static/sass/assets/_anims.scss`; I found no other importer of the common copy in `lms/static/sass`, `cms/static/sass` or `common/static/sass`. Looks orphaned; LMS pass should confirm |
| `common/static/css/tinymce-studio-content.css`, `tinymce-studio-content-fonts.css` (242 lines) | MUST STAY for now | CMS-only (`cms/envs/common.py:553-555`). Consumed by `xmodule/js/src/html/edit.js:76-116`, which scans `<link>`s containing "tinymce" to build TinyMCE `content_css`. If the JS pass finds that editor dead (HTML block uses the MFE editor), these two files and the `style-vendor-tinymce-content` group become CMS-dead |
| `common/static/css/vendor/normalize.css`, `font-awesome.css`, `jquery.qtip.min.css`, `ui-lightness/**`, `html5-input-polyfills/number-polyfill.css` | MUST STAY / SHARED WITH LMS | CMS `style-vendor`; `elements/_vendor.scss:31` references a ui-lightness image |
| `common/static/css/vendor/hint.css` | MUST STAY | only `xblock_iframe.html:118` |
| `common/static/css/vendor/jquery.autocomplete.css`, `jquery.treeview.css`, `indicator.gif`, `images/treeview-*`, `slickgrid/`, `edxnotes/`, `pdfjs/` | SHARED WITH LMS | LMS templates/settings only; no CMS user |
| `common/static/images/{correct,incorrect,partially-correct,unanswered,info}-icon.png`, `spinner.gif` | MUST STAY | `_builtin-block-variables.scss:83-87`; `views/_container.scss:574,596` |
| `common/static/images/{green-pointer,arrow-left,arrow-right}.png` | MUST STAY | xblocks-core `xblock_problem/capa` references them by `/static/images/...`. Finding: extracted block depends on platform static assets |
| `common/static/images/{ml_grading_icon,peer_grading_icon,fullscreen,vcr,hd,cc,open-arrow,closed-arrow,placeholder-image}.png`, `images/fontawesome/`, `images/sequence-nav/` | PROBABLY DEAD (not Studio-specific) | no reference by name in `cms`, `lms`, `common`, `openedx`, `xmodule` or xblocks-core. Outside this audit's scope strictly, listed for the LMS pass |

## Must stay

Entry points and plumbing: `studio-main-v1.scss`, `studio-main-v1-rtl.scss`,
`course-unit-mfe-iframe-bundle.scss`, `_build-v1.scss`, `_build.scss`, `bootstrap/_variables.scss`
(imported by `_build.scss`), `partials/cms/theme/{_variables,_variables-v1,_extras}.scss` (theme
hooks), `vendor/bi-app/*` (LTR/RTL mixins used everywhere), `_reset.scss`, `_base.scss`,
`assets/{_fonts,_graphics,_anims}.scss`, the symlinks `_mixins.scss`, `_mixins-inherited.scss`,
`edx-pattern-library-shims`, and `.gitignore`.

For the unit iframe and block rendering chrome:

* `elements/_xblocks.scss`: `.wrapper-xblock`, `.xblock-header*`, `.xblock-render`,
  `.xblock-message*`, validation messages, metadata settings lists, license widget.
* `views/_container.scss`: `.view-container` content area, `.xblock-items-container`,
  `.move-xblock-modal`, `.modal-lib-preview`, `.modal-add-component-picker`, `.modal-alert`,
  tag count/labels, `.ltiLaunchFrame`.
* `elements/_course-unit-mfe-iframe.scss` and the bundle's own rules (MFE look for headers,
  action menus, add-component buttons, plus overrides for ORA, poll, drag-and-drop v2, Google
  and split_test editors).
* `elements/_modules.scss:1-445`: `%bar-module*`, `.add-xblock-component` (still shown in the
  iframe for split_test pages, `pages/container.js:315-349`), `.paste-component`.
* `elements/_controls.scss` (button placeholders, `%actions-list`, drag handle, drag/drop states),
  `_typography.scss`, `_icons.scss`, `_forms.scss`, `_navigation.scss` (`.nav-dd` action menus;
  sequence-nav rules style block content), `_tooltip.scss`, `_vendor.scss` (jQuery UI tabs for the
  add-problem menu, datepicker/timepicker), `xmodule/_headings.scss`, `_shame.scss` (LaTeX
  compiler, video editor tabs, empty-container message).

For the edit modal / block edit iframe:

* `elements/_modal-window.scss:1-755`: `.modal-window`, sizes, `.edit-xblock-modal`,
  `.editor-with-buttons/-tabs`, `.modal-type-video`, `.move-modal`, and the visibility editor
  (`.xblock-visibility_view`, class built at runtime from the view name).
* `elements/_modal.scss`, `_xmodules.scss` (xmodule editors, video transcripts/translations
  metadata), `_codemirror-overrides.scss`, `_creative-commons.scss`,
  `elements/_system-feedback.scss` (prompts, notifications, alerts used by save/delete flows).

For 404/500/error pages (`base.html` chrome): `elements/_header.scss`, `_footer.scss`,
`_sock.scss`, `_layout.scss` (minus `.wrapper-mast`), `_system-feedback.scss` (`.error-prompt`,
`.back-button`, `.page-banner`), the top of `views/_account.scss` (`.view-util`).

Settings: all `PIPELINE['STYLESHEETS']` groups except `style-xmodule-annotations`.

## Needs a decision

* `views/_export-git.scss` + `export_git.html` (`/export_git/<course>`): a Django-rendered page
  with no MFE replacement that I can see. By the brief it is suspect; the Sass (97 lines) plus
  its share of `elements/_system-help.scss` go only if the page goes.
* `cms/static/sass/bootstrap/**` and `cms/templates/ux/reference/**`,
  `fragments/standalone-page-*.html`: a half-finished Bootstrap migration from years ago, only
  reachable through the DEBUG-only `template/<path>` route (`cms/urls.py:314`) and an unused
  fragment view. I rated it PROBABLY DEAD; confirm nobody wants the dev reference page.
* RTL. `studio-main-v1-rtl.scss` lacks the `_builtin-block-variables` import and the MathJax
  rules that the LTR entry has, and the iframe bundle has no RTL group. Decide whether to fix RTL
  for the kept iframes (see Breadcrumbs) or accept LTR-only and drop the `-rtl` entry and group.
* `large-*-icon.png` (10 files): delete with `library.html`, or keep as fallback?
* `course-unit-mfe-iframe-bundle.scss` carries about 500 lines of selectors for external blocks'
  editors (`.openassessment_*`, `.poll-*`, `.xblock--drag-and-drop--editor`,
  `.google-edit-wrapper`, `.xmodule_DoneXBlock`). That is platform Sass styling other repos'
  markup. Not dead, but it is the reverse of the "blocks do not depend on platform assets" rule.

## Breadcrumbs

* Stop double-loading. The bundle imports `build-v1`, so `course-unit-mfe-iframe-bundle.css`
  already contains everything in `studio-main-v1.css`. Either (a) load only the bundle in the two
  iframe templates and `xblock_iframe.html`, or (b) make the bundle a true overlay: import only
  variables/mixins (`build`, `cms/theme/variables-v1`, `mixins`, `mixins-inherited`, `bi-app`)
  and keep loading main first. (b) halves the CSS and is safer, but the bundle currently
  `@extend`s placeholders from `elements/_controls.scss` etc., so those partials need to be
  importable without emitting rules. Note the load order differs today: chromeless is main then
  bundle, editor is bundle then main.
* The bundle imports `neat/neat` (line 3) and uses no Neat mixin; `studio-main-v1` does not
  import it at all. Likely removable.
* The bundle re-imports `./partials/cms/theme/_variables-v1.scss` by relative path (line 6) after
  `build-v1` already imported the themable `cms/theme/variables-v1`. 139 of that file's lines are
  not `!default`, so this resets any theme override of those variables for the rest of the bundle.
  Probably unintended.
* RTL: because the LTR bundle (a full LTR copy) loads after `studio-main-v1-rtl.css` in
  `container_chromeless.html`, RTL layout is probably overridden there already. Not tested. The
  build already runs `rtlcss` for entries without a hand-written `-rtl.scss`; deleting
  `studio-main-v1-rtl.scss` and adding `-rtl` pipeline groups for both files would give generated
  RTL for free, but changes RTL output from bi-app to rtlcss.
* "v1" naming: there is no v2. Renaming touches `PIPELINE` group names and file names in
  `cms/envs/common.py`, `main_css` in three templates, the literal URLs in
  `common/templates/xblock_v2/xblock_iframe.html:119-120`, and any theme that ships a
  `studio-main-v1.scss`. Low value, nonzero risk; I would leave it.
* After the dead partials go, the 404/500 pages are the only reason for header, footer, sock and
  account styles. A tiny dedicated error-page stylesheet (or a chromeless error template) would
  let `base.html` chrome and about 1,300 more lines of Sass go.
* `cms/static/fonts/OpenSans` duplicates `common/static/fonts/OpenSans`; with `$static-path`
  both resolve under the same static root after collectstatic, so one copy could go.
* The `uses_bootstrap` branches and `<!--[if lte IE 9]>` wrappers in the three kept templates
  are dead weight.
* Not finished: I did not compile anything to measure real CSS size; I did not prove unused
  variables in `_variables-v1.scss` (341 lines) or unused placeholders in `_controls.scss` /
  `_base.scss`; line ranges in section 4 are from selector boundaries, not a rule-by-rule audit;
  out-of-tree themes were not checked.
