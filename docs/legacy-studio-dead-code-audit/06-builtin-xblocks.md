# 06: `_BuiltIn` XBlock classes and everything reachable only from them

Audit pass 6 of 7. Read-only; nothing was built or run. All `path:line` references are to
`openedx-platform` on `kdmccormick/legacy-studio-cleanup` unless prefixed `xblocks-core:` (latest
`main`, `fbfd878`) or `MFE:` (`frontend-app-authoring`).

## Summary

* There are eight built-in/extracted pairs: annotatable, discussion, html, lti, poll_question,
  problem, video, word_cloud. All eight `USE_EXTRACTED_*` settings are `True` in
  `openedx/envs/common.py:2115-2187`. Nothing outside `xmodule/*_block.py` reads the toggles except
  tests.
* The removal set is roughly 54k lines plus 17 MB of binary video fixtures: about 7.6k lines of
  Python, 7.8k lines of Python tests (5.4k of them exercise only built-in classes), 0.8k lines of
  Mako templates, 21k lines of JS source (including 1.7k of legacy Studio video-editor JS), 12k
  lines of JS specs and fixtures, and 5k lines of CSS. Video (about 26k) and problem (about 19k)
  are most of it.
* `xmodule/capa/` is already gone except a 20-line stub. The extracted ProblemBlock vendors capa,
  its templates and its `js/capa` static files. But the default
  `CODE_JAIL_REST_SERVICE_REMOTE_EXEC` (`openedx/envs/common.py:2287`) still points at the stub.
* `about`, `course_info` and `static_tab` already run on the extracted `HtmlBlockMixin`. They stay
  in `xmodule/html_block.py` (about 160 lines survive) and use no built-in code.
* Boilerplate YAML is not dead. The extracted HTML and Problem blocks set `template_dir_name`, and
  the CMS mixes in `ResourceTemplates`, which reads `xmodule/templates/html/*.yaml` and
  `xmodule/templates/problem/blank_common.yaml` from the platform. The MFE sends `boilerplate` on
  create. The copies in `xblocks-core:src/xblock_html/templates/html/` are never read.
* Two platform special cases test `issubclass(..., XmlMixin)` or patch `XmlMixin` directly, and the
  extracted blocks use `LegacyXmlMixin` instead, so those branches silently stopped matching for
  the eight extracted types. These look like live bugs, not dead code (see "Needs a decision").
* `@edxnotes` is applied only to `_BuiltInHtmlBlock`. The extracted HtmlBlock has no equivalent, so
  student notes are already unhooked from HTML blocks in the LMS, and
  `lms/djangoapps/edxnotes/decorators.py` has no remaining production caller.
* xblocks-core has no real imports of `xmodule`, `openedx`, `lms`, `cms` or `edxmako`. Its
  remaining platform dependencies are soft: three runtime services, the `uses_xmodule_styles_setup`
  CSS-class convention, platform CSS variables, `runtime.modulestore` in the video block, and the
  mixed-in `ResourceTemplates` and `XModuleMixin` attributes.
* Shared helpers that must not be deleted with the built-ins: `EditingMixin`, `RawMixin`,
  `XmlMixin`, `MakoTemplateBlockBase`, `XModuleToXBlockMixin`, `shim_xmodule_js`,
  `builtin_assets.py`, `xmodule.js`, `collapsible.js`, `javascript_loader.js`, `raw/edit/xml.js`,
  `widgets/raw-edit.html`, `widgets/metadata-edit.html`, `widgets/metadata-only-edit.html`. Each
  has a non-extracted user, listed below.

## Findings

### 1. Inventory

Toggles are plain Django settings defined in `openedx/envs/common.py:2105-2187` (83 lines including
the section header). Each is read only in its block module, to pick the class and to emit a
`DeprecationWarning`.

| Block type(s) | Built-in class | Toggle | Read at | Entry point (`pyproject.toml`) | xblocks-core class |
|---|---|---|---|---|---|
| `annotatable` | `xmodule/annotatable_block.py:29` `_BuiltInAnnotatableBlock` | `USE_EXTRACTED_ANNOTATABLE_BLOCK` | `:212`, `:220` | `:438` | `xblock_annotatable:AnnotatableBlock` |
| `discussion` | `xmodule/discussion_block.py:40` `_BuiltInDiscussionXBlock` | `USE_EXTRACTED_DISCUSSION_BLOCK` | `:304` | `:446` | `xblock_discussion:DiscussionXBlock` |
| `html` | `xmodule/html_block.py:43` `_BuiltinHtmlBlockMixin`, `:374` `_BuiltInHtmlBlock` | `USE_EXTRACTED_HTML_BLOCK` | `:393`, `:542`, `:550` | `:449` | `xblock_html:HtmlBlock`, `HtmlBlockMixin` |
| `lti` | `xmodule/lti_block.py:270` `_BuiltInLTIBlock` | `USE_EXTRACTED_LTI_BLOCK` | `:999`, `:1007` | `:454` | `xblock_lti:LTIBlock` |
| `poll_question` | `xmodule/poll_block.py:35` `_BuiltInPollBlock` | `USE_EXTRACTED_POLL_QUESTION_BLOCK` | `:262`, `:270` | `:455` | `xblock_poll_question:PollBlock` |
| `problem` | `xmodule/capa_block.py:141` `_BuiltInProblemBlock` | `USE_EXTRACTED_PROBLEM_BLOCK` | `:2468` | `:456` | `xblock_problem:ProblemBlock` |
| `video`, `videoalpha` | `xmodule/video_block/video_block.py:107` `_BuiltInVideoBlock` | `USE_EXTRACTED_VIDEO_BLOCK` | `:1196`, `:1201` | `:464`, `:465` | `xblock_video:VideoBlock` |
| `word_cloud` | `xmodule/word_cloud_block.py:43` `_BuiltInWordCloudBlock` | `USE_EXTRACTED_WORD_CLOUD_BLOCK` | `:325`, `:333` | `:467` | `xblock_word_cloud:WordCloudBlock` |

Notes on the inventory:

* The documented `toggle_default` for discussion and problem still says `False`
  (`openedx/envs/common.py:2161`, `:2171`) although the value is `True`.
* xblocks-core registers its own classes under test-only names (`_html_extracted` and so on,
  `xblocks-core:pyproject.toml:61-70`). These need renaming to the real block types, or the
  platform entry points need re-pointing, when the built-ins go.
* There are no `xblock_asides.v1` or `xmodule`-style entry points for these blocks. The only aside
  is `tagging_aside` (`pyproject.toml:471`).
* Toggle readers outside the block modules are all tests: `xmodule/tests/test_{poll,
  annotatable_block,lti_unit,lti20_unit,html_block,word_cloud}.py`,
  `lms/djangoapps/courseware/tests/test_{lti_integration,video_handlers,word_cloud}.py`,
  `lms/djangoapps/grades/tests/integration/test_problems.py`.

Block classes in `xmodule/` with no extracted counterpart (these stay, and are the sharing boundary
used throughout this report):

| Block type | Class |
|---|---|
| `about`, `course_info`, `static_tab` | `xmodule/html_block.py` `AboutBlock:417`, `CourseInfoBlock:479`, `StaticTabBlock:452` (subclasses of the extracted `HtmlBlockMixin`) |
| `chapter`, `sequential` | `xmodule/seq_block.py` `SectionBlock`, `SequenceBlock` |
| `vertical`, `unit`, `wrapper` | `VerticalBlock`, `UnitBlock`, `WrapperBlock` |
| `conditional`, `split_test`, `randomize` | `ConditionalBlock`, `SplitTestBlock`, `RandomizeBlock` |
| `itembank`, `library_content`, `library` | `ItemBankBlock`, `LegacyLibraryContentBlock`, `LibraryRoot` |
| `course`, `error`, `hidden` | `CourseBlock`, `ErrorBlock`, `HiddenBlock` |
| `customtag`, `custom_tag_template`, and `book`, `discuss`, `image`, `slides`, `videodev` | `xmodule/template_block.py` `CustomTagBlock`, `CustomTagTemplateBlock`, `TranslateCustomTagBlock` |

### 2. Removal set, block by block

Everything in this section is `DEAD VIA BUILT-IN BLOCKS` unless another verdict is given. Order is
smallest and least entangled first. Each block lists what to delete and what must be edited at the
same time.

#### 2.1 Annotatable (about 950 lines)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/annotatable_block.py` (whole file) | 229 | No importers outside its own test; `rg "annotatable_block"` finds only `pyproject.toml:438` and `xmodule/tests/test_annotatable_block.py`. |
| `lms/templates/annotatable.html` | 31 | Only `xmodule/annotatable_block.py:178`. |
| `xmodule/js/src/annotatable/display.js` | 443 | Only in webpack entry `AnnotatableBlockDisplay`. |
| Webpack entries `AnnotatableBlockDisplay`, `AnnotatableBlockEditor` (`webpack.builtinblocks.config.js`) and the `imports-loader` rule at `webpack.common.config.js:326` | | Entry names referenced only at `xmodule/annotatable_block.py:187,200`. |
| `xmodule/static/css-builtin-blocks/AnnotatableBlockDisplay.css`, `AnnotatableBlockEditor.css` | 237 | Only `annotatable_block.py:186,199`. |
| `xmodule/js/spec/annotatable/display_spec.js`, `xmodule/js/fixtures/annotatable.html` | 44 | Spec for the file above. |
| `xmodule/tests/test_annotatable_block.py` | 161 | Parametrised over the toggle (`:154-160`). The built-in half is dead; the extracted half duplicates xblocks-core's own tests. |

Stays: `raw/edit/xml.js` and `widgets/raw-edit.html` (also used by `CustomTagTemplateBlock`,
`xmodule/template_block.py:69-71` and `xmodule/editing_block.py:28`).

#### 2.2 Poll (about 1,050 lines)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/poll_block.py` | 279 | No importers outside tests. |
| `lms/templates/poll.html` | 7 | Only `poll_block.py:144`. |
| `xmodule/js/src/poll/poll.js`, `poll_main.js`, `.gitignore` | 338 | Only in entry `PollBlockDisplay`. |
| Webpack entries `PollBlockDisplay`, `PollBlockEditor`; rules at `webpack.common.config.js:425,434` | | `PollBlockEditor` has no reference anywhere (it is already `DEAD`). |
| `xmodule/static/css-builtin-blocks/PollBlockDisplay.css` | 217 | Only `poll_block.py:145`. |
| `xmodule/stringify.py` and `xmodule/tests/test_stringify.py` | 77 | `stringify_children` is used only by `poll_block.py:216,222` and `html_block.py:244,305` (both built-in). Delete after HTML too. |
| `xmodule/tests/test_poll.py` | 102 | Parametrised over the toggle. |

#### 2.3 Word cloud (about 1,500 lines)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/word_cloud_block.py` | 342 | No importers outside tests. |
| `lms/templates/word_cloud.html` | 51 | Only `word_cloud_block.py:261`. |
| `xmodule/assets/word_cloud/**` (6 files, including a standalone `webpack.config.js` nothing invokes) | 861 | Only entry `WordCloudBlockDisplay`; `resources_dir` at `word_cloud_block.py:113`. |
| Webpack entries `WordCloudBlockDisplay`, `WordCloudBlockEditor`; rule at `webpack.common.config.js:308`; resolve path `:632`; karma line `xmodule/js/karma_xmodule.conf.js:46` (`src/word_cloud/d3.min.js`, a path that no longer exists) | | |
| `xmodule/static/css-builtin-blocks/WordCloudBlockDisplay.css` | 27 | Only `word_cloud_block.py:270`. |
| `xmodule/tests/test_word_cloud.py`; toggle branches in `lms/djangoapps/courseware/tests/test_word_cloud.py:52,76,247,281,300-307` | 188 + branches | |

#### 2.4 LTI (about 2,700 lines)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/lti_block.py` | 1,016 | No importers outside tests. |
| `xmodule/lti_2_util.py` | 370 | Imported only by `lti_block.py:83` and the two LTI tests. |
| `lms/envs/common.py:809-810` (two `XBLOCK_NOAUTH_HANDLER_ALLOWLIST` entries naming `_BuiltInLTIBlock` and `xmodule.lti_2_util`) | 2 | The `xblock_lti` entries at `:811-812` stay. |
| `lms/templates/lti.html`, `lti_form.html` | 109 | Only `lti_block.py:524,535`. |
| `xmodule/js/src/lti/lti.js`, `xmodule/js/fixtures/lti.html` | 71 | Only entry `LTIBlockDisplay`; the fixture has no spec. |
| `xmodule/js/src/raw/edit/metadata-only.js` | 24 | Only entries `LTIBlockEditor` and `WordCloudBlockEditor`. Delete after word cloud too. |
| Webpack entries `LTIBlockDisplay`, `LTIBlockEditor`; rules at `webpack.common.config.js:416,452` | | |
| `xmodule/static/css-builtin-blocks/LTIBlockDisplay.css` | 56 | Only `lti_block.py:525`. |
| `xmodule/raw_block.py:86-106` `EmptyDataRawMixin` | 21 | Used only by built-in lti, word_cloud and video. `RawMixin` in the same file stays (hidden, template blocks). |
| `xmodule/tests/test_lti_unit.py`, `test_lti20_unit.py`; toggle branches in `lms/djangoapps/courseware/tests/test_lti_integration.py:141-158,254-271` | 972 + branches | Parametrised over the toggle. |
| `common/templates/xblock_v2/xblock_iframe.html:301` | | The `'MetadataOnlyEditingDescriptor'` half of the condition is dead once LTI and word cloud go; `'SequenceDescriptor'` stays (split_test, conditional). |

#### 2.5 Discussion (about 400 lines, plus LMS pipeline entries)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/discussion_block.py` | 310 | Two importers need re-pointing to `xblock_discussion`: `openedx/core/djangoapps/discussions/utils.py:16`, `lms/djangoapps/courseware/management/commands/dump_course_structure.py:28`. |
| `lms/templates/discussion/_discussion_inline.html`, `_discussion_inline_studio.html` | 65 | Only `discussion_block.py:224,242`. The extracted block ships `discussion_templates/_discussion_inline.html` and its own bundle. |
| `get_css_dependencies`, `get_js_dependencies` in `openedx/core/lib/xblock_utils/__init__.py`, and their tests `openedx/core/lib/tests/test_xblock_utils.py:122-156` | | Only caller is `discussion_block.py:124-149`. |
| Pipeline groups `style-inline-discussion`, `style-inline-discussion-rtl` (`lms/envs/common.py:1550-1561`) and `lms/static/sass/discussion/inline-discussion.scss`, `inline-discussion-rtl.scss` | 24 + 12 | `PROBABLY DEAD`: `rg "inline-discussion.css"` finds only these settings. Unchecked: whether a theme links the compiled CSS directly. |
| `xmodule/js/src/discussion/display.js` | 21 | `DEAD` already: no webpack entry, no reference anywhere (`rg "InlineDiscussion\b"`). |
| `xmodule/tests/test_discussion.py`; `lms/djangoapps/courseware/tests/test_discussion_xblock.py:167` (asserts the built-in template name) | 185 | These test the extracted class through the platform alias. |

`SHARED WITH LMS`: pipeline groups `discussion` and `discussion_vendor`
(`lms/envs/common.py:1421,1659,1663`) and `common/static/common/js/discussion/**` are also loaded by
`lms/templates/discussion/_js_head_dependencies.html:6`, `_js_body_dependencies.html:13` and teams.

#### 2.6 HTML (about 1,500 lines)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/html_block.py:1-398` (`_BuiltinHtmlBlockMixin`, `_BuiltInHtmlBlock`, `reset_Mixin`) and `:535-559` (`reset_class`, warning) | about 400 | `AboutBlock`, `StaticTabBlock`, `CourseInfoBlock` (`:401-533`) stay and should subclass `xblock_html.HtmlBlockMixin` directly. |
| `xmodule/html_checker.py` | 17 | Only `html_block.py:278`. |
| `xmodule/util/misc.py:36-65` `escape_html_characters`, and `xmodule/tests/test_utils_escape_html_characters.py` | 30 + 63 | Only `html_block.py:360`. This also removes the last `xmodule.util.misc` import of `annotator_mixin`. |
| `xmodule/edxnotes_utils.py` | 17 | Only `html_block.py:373`. See "Needs a decision" (edxnotes). |
| `xmodule/js/src/html/display.js`, `html/imageModal.js` | 137 | Only entries `HtmlBlockDisplay` and `AnnotatableBlockDisplay`. |
| Webpack entry `HtmlBlockDisplay`; rules at `webpack.common.config.js:317` (draggabilly), `:380`, `:398` | | `common/static/js/vendor/draggabilly.js` itself stays (used by `cms/static/js/utils/drag_and_drop.js:1` and `xblock_iframe.html:57`). |
| `xmodule/static/css-builtin-blocks/HtmlBlockDisplay.css` | 507 | Only `html_block.py:103`. |
| `cms/templates/widgets/source-edit.html`, and `cms/templates/widgets/metadata-edit.html:24-36` (the LaTeX "high level source" branch) | 159 + 13 | The branch needs `source_code` in `editable_metadata_fields` and `enable_latex_compiler` in the context. Only the built-in HTML `get_context` (`html_block.py:208`) supplied that; the extracted HTML `studio_view` raises `NotImplementedError` (`xblocks-core:src/xblock_html/block.py:247`). |
| `xmodule/templates/html/latex_html.yaml` | | `PROBABLY DEAD`: it is filtered out unless `course.use_latex_compiler`, and with `source-edit.html` gone there is no LaTeX compiler UI. It is absent from xblocks-core's copy. Unchecked: whether the MFE text editor does anything with LaTeX templates. |
| `xmodule/tests/test_html_block.py` | 373 | Parametrised over the toggle (`:346-373`). `CourseInfoBlockTestCase` (`:247-340`) stays. |

`SHARED WITH LMS` (out of scope, do not delete with the HTML block):

* `xmodule/js/src/html/edit.js` (1,451 lines), webpack entry `HtmlBlockEditor`,
  `lms/templates/widgets/html-edit.html`, `xmodule/static/css-builtin-blocks/HtmlBlockEditor.css`,
  `xmodule/js/spec/html/edit_spec.js` and its two fixtures. The LMS instructor dashboard's bulk
  email editor pretends to be an HTML block: `lms/djangoapps/instructor/views/instructor_dashboard.py:735-748`,
  `lms/templates/instructor/instructor_dashboard_2/instructor_dashboard_2.html:61-62`. That template
  links `css/HtmlBlockEditor.css`, but the file lives under `css-builtin-blocks/`, so the link is
  probably a 404 today.

#### 2.7 Problem (about 18,800 lines)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/capa_block.py` | 2,474 | Four importers need re-pointing to `xblock_problem` (same names exist at `xblocks-core:src/xblock_problem/block.py:137-178`): `xmodule/services.py:32`, `cms/lib/xblock/tagging/tagging.py:11`, `openedx/core/djangoapps/content_libraries/tasks.py:74` (`ProblemBlock`), `openedx/features/personalized_learner_schedules/show_answer/show_answer_field_override.py:8` (`SHOWANSWER`). |
| `xmodule/capa/safe_exec/remote_exec.py` and `__init__.py` (the last of `xmodule/capa/`) | 20 | A back-compat stub. `openedx/envs/common.py:2287` still defaults `CODE_JAIL_REST_SERVICE_REMOTE_EXEC` to it, so change the default first. |
| `xmodule/js/src/capa/display.js`, `imageinput.js`, `schematic.js`, `.gitignore` | 7,830 | Only entry `ProblemBlockDisplay`. xblocks-core has its own copies under `src/xblock_problem/assets/static/js/`. |
| Webpack entry `ProblemBlockDisplay`; rules at `webpack.common.config.js:335,344,353`; the orphan rule at `:443` for `xmodule/js/src/problem/edit.js`, a file that does not exist | | |
| `lms/static/lms/js/spec/main.js:97` (`'capa/display': 'xmodule_js/src/capa/display'`) | 1 | Stale RequireJS path in the LMS karma config. |
| `xmodule/static/css-builtin-blocks/ProblemBlockDisplay.css` | 2,304 | Only `capa_block.py:372`. |
| `xmodule/js/spec/capa/display_spec.js`, `imageinput_spec.js`; fixtures `problem.html`, `problem_content.html`, `problem_content_1240.html`, `checkbox_problem.html`, `radiobutton_problem.html`, `codeinput_problem.html`, `jsinput_problem.html`, `matlabinput_problem.html`, `imageinput.html`, `imageinput.underscore` | 1,696 | |
| `xmodule/tests/test_capa_block.py` | 4,149 | Imports `_BuiltInProblemBlock as ProblemBlock` (`:38`) and patches it 20 times. Tests only the built-in class. |
| `xmodule/tests/test_delay_between_attempts.py`; toggle halves of `lms/djangoapps/grades/tests/integration/test_problems.py:109-114,232-237,353-358` | 307 + branches | The first tests the extracted class through the platform alias. |

Not in the removal set: `problem.html`, `problem_ajax.html`, `status_span.html` and the capa input
templates are no longer in the platform at all. Both the built-in and extracted classes render them
from `xblocks-core:src/xblock_problem/capa/templates/` through the Django loader, because
`xblock_problem.capa` is a plugin app. The same goes for `common/static/js/capa`, which no longer
exists in the platform.

#### 2.8 Video (about 26,000 lines plus 17 MB of fixtures)

| Thing | Lines | Evidence |
|---|---|---|
| `xmodule/video_block/` (`__init__.py`, `video_block.py`, `video_utils.py`, `video_xfields.py`) | 1,561 | One production importer: `lms/djangoapps/course_api/blocks/transformers/video_urls.py:9` uses `rewrite_video_url`; an identical function is at `xblocks-core:src/xblock_video/video_utils.py:30`. Everything else importing `xmodule.video_block` is a test. |
| `lms/templates/video.html` | 213 | Only `video_block.py:490` (`ResourceLoader("lms")`). The extracted block has `templates/video.html`. |
| `xmodule/assets/video/public/js/**` | 9,182 (37 files) | Only entry `VideoBlockDisplay`. |
| `xmodule/js/src/tabs/tabs-aggregator.js` | 190 | Entry `VideoBlockEditor`, which no Python or template references (`rg VideoBlockEditor` finds only the webpack config and a test fixture string). |
| `xmodule/js/src/video/08_video_auto_advance_control.js` | 138 | `DEAD` already: a stale RequireJS duplicate of the file under `assets/video`; no reference. |
| Webpack entries `VideoBlockDisplay`, `VideoBlockEditor`; rule at `webpack.common.config.js:488` | | |
| `xmodule/static/css-builtin-blocks/VideoBlockDisplay.css`, `VideoBlockEditor.css` | 1,423 | `VideoBlockDisplay.css` only at `video_block.py:246,268`. `VideoBlockEditor.css` only as a fixture string in `xmodule/tests/test_util_builtin_assets.py:56` (that test stays; change its fixture). |
| `cms/templates/widgets/tabs-aggregator.html`, `widgets/tabs/metadata-edit-tab.html`, `widgets/video/transcripts.html`, `widgets/video/codemirror-edit.html` | 148 | `tabs-aggregator.html` is the built-in video `mako_template` (`video_block.py:147`); the next two are its `tabs` (`:138,143`). `codemirror-edit.html` has no includer at all. The extracted block still carries vestigial `tabs` and `js_module_name` attributes (`xblocks-core:src/xblock_video/block.py:140-145`) but its `studio_view` renders none of them (`:239-253`). |
| `cms/static/js/views/video/**` (6 files), `cms/static/js/spec/video/**` (6 files), `cms/templates/js/video/**` (11 files) | 1,742 + 1,806 + 232 | The legacy transcript and translations editor. Loaded from `widgets/video/transcripts.html:35`, and imported by `cms/static/js/views/metadata.js:7-9` for the `VideoList`, `VideoTranslations` and `VideoID` field types (`:101-102,136-165`). Those types are produced only by a video block's `editable_metadata_fields`, and the extracted `studio_view` returns a bare `data-metadata` div for the MFE, never the metadata editor wrapper. Needs `metadata.js` and `cms/static/js/models/metadata.js:117` trimmed in the same change. This is on the kept `xblock_edit_view` path, so the owner of that path should confirm. |
| `upload_transcripts`, `download_transcripts`, `choose_transcripts`, `rename_transcripts` in `cms/djangoapps/contentstore/views/transcripts_ajax.py:239-319,585-694`, their routes `cms/urls.py:59,60,62,64`, and their tests in `views/tests/test_transcripts.py` | about 240 + tests | `PROBABLY DEAD`. Only caller was `cms/static/js/views/video/transcripts/utils.js`. The MFE uses only `transcripts/check` and `transcripts/replace` (`MFE:src/editors/data/services/cms/urls.ts:107,111`). Unchecked: external API clients. |
| `xmodule/js/karma_xmodule_webpack.conf.js`, `karma_runner_webpack.js`, and `package.json` script `test-xmodule-webpack` | 139 | The webpack karma suite runs only video specs plus `time_spec.js`. |
| `xmodule/js/spec/video/**` (31 files), `spec/time_spec.js`, `spec/video_helper.js`, `spec/tabs/edit.js`; fixtures `video*.html` (10), `tabs-edit.html`, `test.mp4`, `test.ogv`, `test.webm`, `poster.jpg`, `fixtures/hls/**` (21 files) | 8,247 text + 17 MB | `spec/helper.js` (325 lines) is shared with the vanilla suite but is mostly video stubs; trim it. |
| `xmodule/tests/test_video.py` | 1,165 | Imports `_BuiltInVideoBlock as VideoBlock` (`:42`). |
| Sass for the built-in video editor: `cms/static/sass/elements/_xmodules.scss:37-230` (`.xmodule_VideoBlock` editor rules), `cms/static/sass/elements/_modal-window.scss:580-660` (`.xmodule_edit.xmodule_VideoBlock .editor-with-tabs`), `cms/static/sass/_shame.scss:119` | about 280 | `PROBABLY DEAD`: these style markup that only `tabs-aggregator.html` and the legacy transcript JS produce. Line ranges are approximate; the Sass pass should confirm. |

### 3. Dead after all eight are gone (shared only among built-ins)

| Thing | Verdict | Evidence |
|---|---|---|
| `openedx/envs/common.py:2105-2187`, the eight toggles | `DEAD VIA BUILT-IN BLOCKS` | See inventory. |
| `xmodule/raw_block.py:86-106` `EmptyDataRawMixin` | `DEAD VIA BUILT-IN BLOCKS` | lti, word_cloud, video only. |
| `xmodule/stringify.py`, `xmodule/html_checker.py`, `xmodule/edxnotes_utils.py`, `xmodule/lti_2_util.py`, `xmodule/util/misc.py:36-65` | `DEAD VIA BUILT-IN BLOCKS` | See per-block tables. |
| `webpack.builtinblocks.config.js` entries `CustomTagBlockDisplay`, `PollBlockEditor`, `SequenceBlockEditor`, `SplitTestBlockDisplay` | `DEAD` | Each bundles only `xmodule.js` and no Python or template names them. |
| `lms/djangoapps/courseware/views/views.py:1585-1587` (`is_extracted` custom attribute) | `DEAD VIA BUILT-IN BLOCKS` | Rollout telemetry only. |
| `xmodule/assets/README.rst` | needs rewrite | Describes ProblemBlock, HtmlBlock and AnnotatableBlock as the example built-in blocks and links a `static_content.py` that no longer exists. |
| `xmodule/templates.py` (`all_templates`) | `DEAD` | No caller anywhere, tests included; it imports test factories at module level. |
| `xmodule/util/duedate.py` and `xmodule/tests/test_util_duedate.py` | `DEAD` | `get_extended_due_date` has no caller except its test. |
| `get_instructions`, `get_extension` in `xmodule/annotator_mixin.py:13-30` | `DEAD` | Test-only. `html_to_text` in the same file stays (`cms/djangoapps/contentstore/courseware_index.py:18`). |
| `style-xmodule-annotations` pipeline group, `cms/envs/common.py:577-593` | `PROBABLY DEAD` | No template references the group name. Not reached from a built-in block; noted in passing. |

### 4. Special cases

**(a) `about`, `course_info`, `static_tab`.** Covered by the extracted class.
`xmodule/html_block.py:390-396` sets `HtmlBlockMixin` to `xblock_html.HtmlBlockMixin`, and the three
variants subclass it (`:417,452,479`). They use no built-in code. Two things keep platform code
alive for them:

* `AboutBlock` mixes in `ResourceTemplates` explicitly, because the LMS does not have it in
  `XBLOCK_MIXINS`. `xmodule/modulestore/__init__.py:1328-1329` calls
  `about_block.get_template('overview.yaml')` on course creation, so
  `xmodule/templates/about/overview.yaml` is `MUST STAY`.
* `CourseInfoBlock.get_html` (`:493-510`) calls the extracted `get_html` and falls back to
  `render_lms_template("courseware/course_updates.html")`. Its own comment says the fallback
  "should no longer be called on production". `SHARED WITH LMS`; not in this removal set.

**(b) capa.** xblocks-core vendors capa completely (`xblocks-core:src/xblock_problem/capa/`:
Python, 26 templates, `static/js/capa/**`, registered as plugin app `xblock_problem.capa`). The
platform already imports capa from there: `xmodule/capa_block.py:46-50`, `xmodule/services.py:19`,
`xmodule/library_content_block.py:25`, `lms/djangoapps/instructor_task/tasks_helper/module_state.py:13`,
`openedx/core/djangoapps/content/block_structure/tasks.py:13`,
`cms/djangoapps/contentstore/rest_api/v2/views/utils.py:7`. Nothing in `xmodule/capa/` is needed
by the extracted block. The only blocker to deleting the directory is the settings default noted
in 2.7.

**(c) video.**

* Transcript utilities live in `openedx/core/djangoapps/video_config/transcripts_utils.py` (1,160
  lines) and are reached by the extracted block only through the `video_config` runtime service
  (`openedx/core/djangoapps/video_config/services.py`). `MUST STAY`.
* edxval: the extracted block imports `edxval.api` lazily inside a function
  (`xblocks-core:src/xblock_video/video_utils.py:174`). The built-in module-level
  `try: import edxval.api` (`video_block.py:89-92`) dies with the file.
* `VideoStudentViewHandlers` and `VideoStudioViewHandlers` are already the xblocks-core classes;
  the built-in imports them from `xblock_video.video_handlers` (`video_block.py:37`). The
  `studio_transcript` handler is called by the MFE video editor
  (`MFE:src/editors/data/services/cms/urls.ts:79`, `MFE:src/editors/data/redux/thunkActions/video.js:397`). `MUST STAY`
  (and it lives in xblocks-core).
* Bumper: `xblock_video.bumper_utils` in xblocks-core. Nothing platform-side.
* Studio metadata editor: the extracted `studio_view` returns only
  `<div data-metadata="...">` for the MFE to parse (`xblocks-core:src/xblock_video/block.py:239-253`).
  The Django tabbed editor, the Basic tab transcript widget and their JS are in the removal set (2.8).
* `cms/djangoapps/contentstore/views/transcripts_ajax.py`: `check_transcripts` and
  `replace_transcripts` are `MUST STAY` (MFE video editor, and wrapped by
  `rest_api/v0/views/transcripts.py:77,95` and `rest_api/v1/youtube_transcripts_service.py:119,124`).
  The other four views are `PROBABLY DEAD` (2.8).
* `cms/djangoapps/contentstore/views/transcript_settings.py`: all `MUST STAY`. The MFE Videos page
  calls `transcript_preferences` and `transcript_credentials`
  (`MFE:src/files-and-videos/videos-page/data/api.js:239,263,288`) and receives the upload, download and
  delete handler URLs from the backend.

**(d) `xmodule/js/src` pieces still needed by non-extracted blocks.** All `MUST STAY`:

| File | Kept by |
|---|---|
| `xmodule.js` (`XModuleShim` entry, `webpack.common.config.js:139`; `common/templates/xmodule_shim.html`) | `shim_xmodule_js` callers: seq, conditional, split_test, item_bank, template, `MakoTemplateBlockBase.studio_view`; also `cms/static/js/spec_helpers/edit_helpers.js:11` |
| `sequence/display.js`, `sequence/edit.js` | `SequenceBlockDisplay` (`seq_block.py:454,608`), `ConditionalBlockEditor`, `SplitTestBlockEditor` |
| `conditional/display.js` | `ConditionalBlockDisplay` (`conditional_block.py:212`) |
| `collapsible.js`, `javascript_loader.js` | Bundled into `ConditionalBlockDisplay`. `conditional/display.js` does not reference either global, so they are kept only by the entry list (see Breadcrumbs). |
| `raw/edit/xml.js` | `CustomTagBlockEditor` (`template_block.py:70`) |
| `vertical/edit.js` | `LibraryContentBlockEditor` (`item_bank_block.py:341`) |
| `html/edit.js` | LMS instructor dashboard (`SHARED WITH LMS`, see 2.6) |
| `xmodule/assets/{vertical,split_test,library_content}/**`, `xmodule/js/public/js/*` symlinks | Their blocks |
| `xmodule/js/karma_xmodule.conf.js`, `karma_runner.js`, `spec/{xmodule_spec,collapsible_spec,helper}.js`, `spec/sequence/`, `spec/split_test/`, `spec/main_requirejs.js` | The vanilla suite for the above |
| CSS: `SequenceBlockDisplay.css`, `CustomTagBlockEditor.css` | `seq_block.py:453,607`, `template_block.py:69` |

**(e) Boilerplate / component templates.** Still read, for extracted blocks, from the platform:

* `ResourceTemplates` (`xmodule/x_module.py:781-912`) resolves templates from the `xmodule` package
  only (`get_template_dir`, `:844-858`) plus `CUSTOM_RESOURCE_TEMPLATES_DIRECTORY`. The CMS inserts
  it into `XBLOCK_MIXINS` (`cms/envs/common.py:461`).
* The extracted classes opt in by attribute: `template_dir_name = "html"`
  (`xblocks-core:src/xblock_html/block.py:186`) and `"problem"`
  (`xblocks-core:src/xblock_problem/block.py:227`), each with a `filter_templates` classmethod.
* Readers: `cms/djangoapps/contentstore/views/component.py:329-332` (builds the component picker
  data the MFE shows) and `cms/djangoapps/contentstore/xblock_storage_handlers/create_xblock.py:31-39`
  (`get_template(boilerplate)`). The MFE sends `boilerplate`
  (`MFE:src/course-unit/add-component/AddComponent.tsx:214-237`, `MFE:src/course-unit/unit-sidebar/AddSidebar.tsx:151-159`).
* So `xmodule/templates/html/{raw,announcement,anon_user_id,iframe,zooming_image}.yaml`,
  `xmodule/templates/problem/blank_common.yaml` and `xmodule/templates/about/overview.yaml` are
  `MUST STAY` for now, and this is a platform-static dependency of the extracted blocks (finding
  4.6 below). `xmodule/templates/test/*` are fixtures for `xmodule/tests/test_resource_templates.py`.
  `xmodule/templates/item_bank/*` belong to a non-extracted block.

### 5. xblocks-core cross-check

`rg` over `xblocks-core:src/**/*.py` (tests excluded) for imports of `xmodule`, `openedx`, `lms`,
`cms`, `common.djangoapps`, `edxmako`: no real imports. The three textual hits for
`openedx.core.djangolib.markup` (`xblock_poll_question/block.py:41`, `xblock_discussion/block.py:46`)
are inside docstrings. Remaining dependencies on the platform:

| # | Dependency | Where | What it keeps alive |
|---|---|---|---|
| 5.1 | `uses_xmodule_styles_setup = True` | `xblock_problem/block.py:232`, `xblock_video/block.py:147`, `xblock_html/block.py:185` | The special case in `openedx/core/lib/xblock_utils/__init__.py:117-128` that adds `xmodule_display` / `xmodule_edit` / `xmodule_<Class>` CSS classes. The extracted CSS depends on it (508 `xmodule_` selectors in `xblock_problem/assets/static/css/ProblemBlockDisplay.css`). Also `lms/templates/public_video_share_embed.html:114` and `cms/static/sass/elements/_xblocks.scss:167-202` select on these classes. |
| 5.2 | Poll CSS selects `.xmodule_display.xmodule_PollBlock` | `xblock_poll_question/static/css/poll.css:198-263` | Nothing: the extracted poll block does not set `uses_xmodule_styles_setup` and its template does not add the classes, so those rules probably never match. Likely an xblocks-core styling bug. `poll.js:141,164` also looks for `.xmodule_ConditionalModule`, a class nothing emits. |
| 5.3 | CSS custom properties (`--baseline`, `--forum-*`, `--correct`, and so on; about 100 variables) | All extracted CSS | `common/static/sass/_builtin-block-variables.scss` (119 lines), imported by `lms/static/sass/_variables.scss:3`, `cms/static/sass/studio-main-v1.scss:22`, `cms/static/sass/course-unit-mfe-iframe-bundle.scss:1`. Platform static asset by design (issue 35173). `MUST STAY`. |
| 5.4 | Runtime services `video_config`, `discussion_config_service`, plus `sandbox`, `xqueue`, `cache`, `replace_urls`, `call_to_action`, `rebind_user`, `completion`, `settings`, `request_cache`, `user`, `i18n` | `xblock_video`, `xblock_discussion`, `xblock_problem`, `xblock_lti` | `openedx/core/djangoapps/video_config/services.py`, `openedx/core/djangoapps/discussions/services.py`, `xmodule/services.py`, `xmodule/util/sandboxing.py`. These are service APIs, so allowed. `MUST STAY`. |
| 5.5 | `self.runtime.modulestore` | `xblock_video/video_handlers.py:153` (`get_course` for `static_asset_path`), `xblock_video/block.py:590` (`update_item`) | A platform-internal runtime attribute, not a service. Rule violation; should move behind `video_config`. |
| 5.6 | `template_dir_name` + mixed-in `ResourceTemplates` | `xblock_html/block.py:186`, `xblock_problem/block.py:227` | `xmodule/templates/{html,problem}/*.yaml` (see 4e). The copies in `xblock_html/templates/html/*.yaml` are unused. |
| 5.7 | Attributes from `XModuleMixin` / `InheritanceMixin` via `XBLOCK_MIXINS` | `editable_metadata_fields` (`xblock_html/block.py:302`), `super().non_editable_metadata_fields` (`xblock_html/block.py:489`, `xblock_problem/block.py:598`), `self.location` (annotatable, problem), `graceperiod`, `due`, `show_correctness`, `matlab_api_key` (problem, lti) | `XModuleMixin` stays regardless (non-extracted blocks and `openedx/envs/common.py:51`). Soft dependency. |
| 5.8 | Modulestore XML runtime API | `xblocks_core/legacy_utils/xml_utils.py:377-426,478,498-547`: `runtime.id_generator`, `runtime.parse_asides`, `runtime.get_policy`, `runtime.resources_fs`, `runtime.export_fs` | `XMLImportingModuleStoreRuntime` and the export runtime. Soft dependency on platform internals. |
| 5.9 | `xmodule_handler` handler name and `ajax_url` | `xblock_problem/block.py:2565-2572` | `lms/djangoapps/courseware/block_render.py:986-988` (transaction naming) still has a live reason to special-case `xmodule_handler`. |
| 5.10 | `getattr(self.runtime, "is_author_mode")`, `"suppports_state_for_anonymous_users"` | `xblock_problem/block.py:440,572,914`, `xblock_video/block.py:277,467` | Runtime attributes, read defensively. Soft. |
| 5.11 | `settings.STATIC_URL + "js/capa/..."`, `"js/vendor/CodeMirror/octave.js"` | `xblock_problem/capa/inputtypes.py:612-613,949,1049,1184,1268,1462,1494` | `js/capa/**` is served from xblocks-core's own app static dir, so no platform file is needed. `js/vendor/CodeMirror/octave.js` (`:949`, matlab input) is a platform static path: it keeps `common/static/js/vendor/CodeMirror/octave.js` alive (the file exists). Platform static dependency. |
| 5.12 | `edxval.api` (lazy), `submissions.api`, `codejail`, `chem`, `edx_django_utils`, `edx_toggles` | video, capa | Separate packages, not platform internals. |

### 6. Platform code that special-cases built-in blocks

| Thing | Verdict | Notes |
|---|---|---|
| `openedx/core/lib/xblock_utils/__init__.py:117-128` (`uses_xmodule_styles_setup`) | `MUST STAY` for now | Still set by three extracted blocks and by `seq_block.py:256`. The built-in lti, poll and annotatable setters go away. |
| `openedx/core/lib/xblock_utils/__init__.py:440-463` (`xblock_resource_pkg` docstring and `xmodule.` special case) | `MUST STAY`, docstring stale | Names HtmlBlock and ProblemBlock as `builtin_assets` users. |
| `openedx/core/djangoapps/xblock/runtime/runtime.py:424-440` (rewrites relative resource URLs from `builtin_assets.py`) | `MUST STAY` for now | After removal the only `builtin_assets` users are seq, vertical, conditional, split_test, item_bank and template blocks. Whether any of those render in the openedx_content runtime decides if this can go. Not checked. |
| `common/templates/xblock_v2/xblock_iframe.html:301` | partly dead | See 2.4. |
| `cms/static/js/views/xblock_editor.js:31,54-55` and `cms/static/js/views/modals/edit_xblock.js:114` (`hasCustomTabs`, `.editor-with-tabs`) | `DEAD VIA BUILT-IN BLOCKS` | Only `tabs-aggregator.html` emits `.editor-with-tabs`. Kept-path JS; needs an edit, not a file delete. |
| `lms/djangoapps/courseware/views/views.py:1585-1587` | `DEAD VIA BUILT-IN BLOCKS` | `is_extracted` telemetry. |
| `lms/envs/common.py:809-810` | `DEAD VIA BUILT-IN BLOCKS` | Allowlist entries for built-in LTI. |
| `xmodule/x_module.py:1025-1375` `_ModuleSystemShim` | breadcrumb | Of its deprecated attributes only `seed` (`randomize_block.py`) and `user_is_staff` (`split_test_block.py`, `openedx/core/djangoapps/xblock/runtime/shims.py`) have in-repo production users once built-ins go. xblocks-core uses none. Third-party XBlocks may. |
| `cms/djangoapps/contentstore/helpers.py:573,598` and `openedx/core/lib/xblock_serializer/utils.py:219-225` | see "Needs a decision" | Class-based checks against platform `XmlMixin` that extracted blocks no longer satisfy. |

No toggle or `_BuiltIn` special-casing was found in `olx_rest_api`, `content_libraries`,
`xmodule/modulestore/xml*.py`, `xblock_django`, or `lms/djangoapps/courseware/block_render.py`
(`rg "_BuiltIn|USE_EXTRACTED|is_extracted"` over `lms cms openedx common xmodule/modulestore`).

### 7. Size of the removal set

| Block | Python | Tests (py) | Templates | JS source | JS specs + fixtures | CSS | Total (approx.) |
|---|---|---|---|---|---|---|---|
| annotatable | 229 | 161 | 31 | 443 | 44 | 237 | 1,150 |
| poll (+ `stringify`) | 309 | 149 | 7 | 338 | 0 | 217 | 1,020 |
| word_cloud | 342 | 188 | 51 | 861 | 0 | 27 | 1,470 |
| lti (+ `lti_2_util`, `EmptyDataRawMixin`, `metadata-only.js`) | 1,409 | 972 | 109 | 58 | 37 | 56 | 2,640 |
| discussion | 310 | 185 | 65 | 21 | 0 | 24 (scss) | 600 |
| html (+ `html_checker`, `edxnotes_utils`, `escape_html_characters`) | about 465 | 436 | 172 | 137 | 0 | 507 | 1,720 |
| problem (+ `xmodule/capa` stub) | 2,494 | 4,456 | 0 | 7,830 | 1,696 | 2,304 | 18,780 |
| video (+ legacy Studio transcript editor) | about 1,800 | 1,165 | 361 | 11,252 | 10,192 | about 1,700 | 26,470 |
| toggles and misc. (3) | about 250 | 64 | 0 | 0 | 0 | 0 | 310 |
| **Total** | **about 7,600** | **about 7,800** | **about 800** | **about 20,900** | **about 12,000** | **about 5,100** | **about 54,000** |

File counts: about 20 Python modules, 12 Python test modules, 14 Mako templates, about 75 JS
source files (37 under `xmodule/assets/video`), about 95 spec and fixture files (plus 25 binary
fixtures, 17 MB), 9 CSS files, 11 underscore templates. Counts are `wc -l` on the listed files;
partial-file removals are estimated from line ranges. Of the Python tests, about 5,400 lines test
only built-in classes (`test_capa_block.py`, `test_video.py`, `test_stringify.py`,
`test_utils_escape_html_characters.py`); the remaining 2,300 are toggle-parametrised or test the
extracted class through the platform alias.

## Must stay

* `xmodule/html_block.py:401-533`: `AboutBlock`, `StaticTabBlock`, `CourseInfoBlock` and their
  field classes. `cms/djangoapps/contentstore/course_info_model.py:24` imports `CourseInfoBlock`.
* `xmodule/templates/html/*.yaml` (except possibly `latex_html.yaml`),
  `xmodule/templates/problem/blank_common.yaml`, `xmodule/templates/about/overview.yaml`,
  `xmodule/templates/item_bank/*`, and `ResourceTemplates` in `xmodule/x_module.py` (4e).
* `xmodule/editing_block.py` (`EditingMixin`): still used by `xmodule/template_block.py:24`.
  `cms/templates/widgets/raw-edit.html` with it.
* `xmodule/raw_block.py` `RawMixin`: `hidden_block.py:15`, `template_block.py:22`.
* `xmodule/xml_block.py` (`XmlMixin`, `serialize_field`, `deserialize_field`): seq, vertical,
  conditional, split_test, randomize, item_bank, hidden, template blocks;
  `openedx/core/lib/xblock_serializer/block_serializer.py:13`.
* `xmodule/mako_block.py`, `xmodule/studio_editable.py`, `XModuleMixin`, `XModuleToXBlockMixin`,
  `shim_xmodule_js`: non-extracted blocks (matrix in the Summary and 4d).
* `xmodule/util/builtin_assets.py`: seq, vertical, conditional, split_test, item_bank, template
  blocks, `xmodule/x_module.py:205`, and `cms/djangoapps/contentstore/views/preview.py:384`.
* `cms/templates/widgets/metadata-edit.html` (minus lines 24-36), `metadata-only-edit.html`
  (split_test, `split_test_block.py:154`), `sequence-edit.html` (vertical).
* JS and CSS listed in 4d.
* `common/static/sass/_builtin-block-variables.scss` (5.3).
* `openedx/core/djangoapps/video_config/**`, `openedx/core/djangoapps/discussions/services.py`,
  `xmodule/services.py`, `xmodule/util/sandboxing.py`: the service layer the extracted blocks use.
* `transcript_settings.py` (all), `transcripts_ajax.py` `check_transcripts` / `replace_transcripts`
  and their helpers (4c).
* `XMODULE_ROOT / "static"` in `STATICFILES_DIRS` (`openedx/envs/common.py:165`): still needed for
  `SequenceBlockDisplay.css`, `CustomTagBlockEditor.css` and the LMS's `HtmlBlockEditor.css`, even
  though its comment says it can go once blocks are extracted.
* LMS and CMS integration tests that exercise the extracted blocks through the platform runtime
  (`lms/djangoapps/courseware/tests/test_video_mongo.py`, `test_video_handlers.py`,
  `test_video_xml.py`, `test_lti_integration.py`, `test_word_cloud.py`, `test_discussion_xblock.py`,
  `cms/.../test_transcripts.py`): keep, minus the toggle branches.

## Needs a decision

1. **`issubclass(xblock_class, XmlMixin)` no longer matches extracted blocks.**
   `cms/djangoapps/contentstore/helpers.py:573-580,598-600` adds an `x-is-pointer-node="no"`
   attribute before `parse_xml` so that a node with only `url_name` is not treated as a pointer to
   a file. The check is against the platform `XmlMixin`; the eight extracted blocks subclass
   `xblocks_core.legacy_utils.xml_utils.LegacyXmlMixin`, which has the same pointer-node behaviour
   and even lists `x-is-pointer-node` among attributes to strip (`xblocks-core:src/xblocks_core/legacy_utils/xml_utils.py:196`).
   So the hack is skipped for exactly the blocks it was written for (the comment names capa). This
   path is clipboard paste and library sync. I did not run it; it needs a test with a bare
   `<problem url_name="x"/>` style node. Fix is either a duck-typed check or having the extracted
   mixin handle it.
2. **`override_export_fs` patches the wrong class.**
   `openedx/core/lib/xblock_serializer/utils.py:219-225` sets `XmlMixin.export_to_file` globally
   "so this applies to child blocks that get loaded during export". Extracted child blocks get
   `export_to_file` from `LegacyXmlMixin` (`xml_utils.py:485`), which is not patched. The top-level
   block is still covered by the instance-level patch at `:216-218`. Effect to verify: serialising
   a container whose children are extracted blocks through this path.
3. **EdX Notes on HTML blocks.** The `@edxnotes` decorator (`xmodule/html_block.py:373`,
   `xmodule/edxnotes_utils.py`) wraps only `_BuiltInHtmlBlock.get_html`. With the toggle on, the
   LMS serves `xblock_html.HtmlBlock`, which has no such wrapper (`rg edxnotes xblocks-core/src`:
   nothing). So `lms/djangoapps/edxnotes/decorators.py` (69 lines) and its wrapper template have
   no production caller, and the notes UI has nothing to attach to in HTML blocks. Either the
   feature is being dropped (then the decorator and the wrapper are dead, LMS side) or it needs a
   runtime-level hook. LMS scope, so recorded here only.
4. **`CODE_JAIL_REST_SERVICE_REMOTE_EXEC` default** (`openedx/envs/common.py:2287`) points at the
   deprecated `xmodule.capa.safe_exec.remote_exec` stub. Change the default to
   `xblock_problem.capa.safe_exec.remote_exec.send_safe_exec_request_v0`; whether the stub then
   needs a deprecation window for operators who set the old path explicitly is a policy call.
5. **Boilerplate YAML ownership.** Either xblocks-core should serve its own templates (it already
   has copies for HTML) or the platform keeps `xmodule/templates/{html,problem}`. Today the
   extracted blocks depend on platform files through a mixin they do not import.
6. **`xblock_video` uses `runtime.modulestore`** (5.5). Against the stated rule; needs a service
   method.
7. **Duplicate tests.** About 2,300 lines of `xmodule/tests/test_{annotatable_block,html_block,
   lti_unit,lti20_unit,poll,word_cloud,delay_between_attempts,discussion}.py` test the extracted
   classes from inside the platform. Delete as duplicates of xblocks-core's suites, or keep as
   integration coverage?
8. **Stale mocks.** `lms/djangoapps/courseware/tests/test_video_mongo.py:1172,1196,1283,1297,1443,
   1483,1574` and `xmodule/modulestore/tests/test_cross_modulestore_import_export.py:61` patch
   `xmodule.video_block.video_block.edxval_api`, a module the extracted block never reads. Those
   tests either no longer test what they claim or pass by accident; they need rework before the
   module is deleted.
9. **Legacy transcript views** `upload`, `download`, `choose`, `rename` (2.8): dead for Studio, but
   they are unversioned JSON endpoints. Remove now or deprecate?
10. **`CourseInfoBlock.get_html` Mako fallback** and `lms/templates/courseware/course_updates.html`:
    the code comment says it is test-only. Out of this pass's scope.

## Breadcrumbs

* `ConditionalBlockDisplay` bundles `collapsible.js` and `javascript_loader.js`, but
  `conditional/display.js` uses neither global. Once the problem and HTML bundles are gone, those
  two files (218 lines) and `spec/collapsible_spec.js` can probably go too, if no third-party block
  relies on the `Collapsible` or `JavascriptLoader` globals leaking from that bundle.
* After removal, `webpack.builtinblocks.config.js` shrinks to six live entries: Conditional
  display and editor, CustomTag editor, LibraryContent editor, Sequence display, SplitTest editor,
  plus the LMS-only `HtmlBlockEditor`. The 23-rule `imports-loader` block at
  `webpack.common.config.js:284-505` shrinks to about seven rules. That is small enough to fold
  into `webpack.common.config.js` or to convert to plain `local_resource_url` fragments.
* `add_css_to_fragment` would have two callers left (`seq_block.py`, `template_block.py`).
* `cms/static/js/views/metadata.js` loses its three video field types and its only reason to
  import `js/views/video/**`; `Metadata.FileUploader` (`:581`) should be checked for other users.
* `xmodule/js/spec/helper.js` is mostly YouTube and video stubs.
* The `xmodule_js` symlinks (`cms/static/xmodule_js`, `lms/static/xmodule_js`) and the
  `xmodule_js/common_static/...` paths in `cms/static/cms/js/spec/main.js` and
  `lms/static/lms/js/spec/main.js` exist only for karma; another pass may own them.
* xblocks-core cleanups to file upstream: vestigial `tabs` / `js_module_name` on `VideoBlock`,
  unmatched `.xmodule_PollBlock` selectors, unused `xblock_html/templates/html/*.yaml`, test-only
  `_*_extracted` entry point names.
* Not finished: I did not open the `.po` files for strings that exist only in removed templates; I
  did not verify the Sass line ranges in 2.8 rule by rule; and items 1 and 2 under "Needs a
  decision" are from reading code, not from running it.
