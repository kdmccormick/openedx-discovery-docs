# How XBlock translations reach the platform

* **Discovered:** 2026-11-16, with additions on 2026-11-23 and 2026-11-24
* **Checked against:** openedx-platform `449f6c42278`, xblocks-core `3bbf906` (and `78ff5a6` for the
  extraction section), openedx-translations `54a1facd21`
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by
  Claude Fable 5.2 on 2026-12-16.

How translated strings get from openedx-translations into a running platform, which translator each
kind of XBlock string uses, and why the blocks in xblocks-core looked translated before they had
catalogs of their own.

## The three OEP-58 paths

**The platform itself.** Strings are extracted into one big catalog,
`translations/edx-platform/conf/locale/<lang>/LC_MESSAGES/{django,djangojs}.po`.
`make pull_translations` atlas-pulls it into `conf/locale`, which is on Django's `LOCALE_PATHS`.
The built-in blocks under `xmodule/` are extracted here like any other platform code. In the `en`
catalog at the time, 652 of 2501 `django` msgid blocks and 303 of 2110 `djangojs` blocks referenced
`xmodule/` paths.

**Non-XBlock plugins.** `pull_plugin_translations` atlas-pulls
`translations/*/<module>/conf/locale` into `conf/plugins-locale/plugins/<module>`, and
`openedx/core/djangoapps/plugins/settings/production.py` appends each non-empty directory to
`LOCALE_PATHS`. So plugin catalogs are part of Django's global translator.

**XBlocks.** `pull_xblock_translations` (`common/djangoapps/xblock_django/translation.py`) lists
installed `xblock.v1` entry points, takes each class's root module name
(`xmodule.modulestore.api.get_xblock_root_module_name`), skips `xmodule`, and atlas-pulls
`translations/*/<module>/conf/locale:<module>` into `conf/plugins-locale/xblock.v1/<module>/`. The
repo name is a glob, so only the Python module name matters (platform ADR 0019, atlas ADR 0001).
`compile_xblock_translations` runs `msgfmt` on the result. For blocks that set
`i18n_js_namespace`, it also emits a namespaced JS catalog at
`static/js/xblock.v1-i18n/<module>/<locale>.js`.

## XBlock catalogs are only used by the i18n service

XBlock catalogs are not added to `LOCALE_PATHS`. They are consulted only by `XBlockI18nService`
(`xmodule/modulestore/django.py:379`), which does
`gettext.translation('django', conf/plugins-locale/xblock.v1/<module>, [lang])` and, on `OSError`
(no catalog for that language), falls back to `django.utils.translation`. The docstring calls this
"translations by coincidence". Two consequences:

1. The fallback is all-or-nothing per language. Once a per-block catalog exists for a language, a
   msgid that is missing or empty in it comes back untranslated. The service does not then consult
   the platform catalog.
2. Anything that does not go through the i18n service never sees the per-block catalog at all.

## Which translator each kind of string uses

Surveyed in xblocks-core at `3bbf906`.

| Channel | Where | Translator used | Covered by a per-block catalog? |
|---|---|---|---|
| `self.runtime.service(self, "i18n").gettext` inside methods | most blocks (problem has about 15 call sites, video, lti, pdf, word_cloud, poll, annotatable) | `XBlockI18nService` | yes |
| `gettext_noop as _` on field `display_name` and `help` | html, lti, video, annotatable, word_cloud, poll, pdf | translated later by the service via `editable_metadata_fields` (`x_module.py:665`) | yes |
| `ResourceLoader.render_django_template(..., i18n_service=...)` | lti (`lti.html`), annotatable, pdf | the service, via `xblock.utils.templatetags.i18n` | yes |
| `render_django_template(...)` without `i18n_service` | word_cloud, poll, lti (`lti_form.html`), video (`video.html`), discussion (studio template) | Django global | no |
| Django `render_to_string` with `{% trans %}` | problem (`capa/templates/problem.html`, for example "Grading method:"), discussion, capa checker | Django global | no |
| module-level `from django.utils.translation import gettext` | `xblock_problem/markup.py`, `capa/safe_exec/remote_exec.py`, lazy imports in poll and discussion | Django global | no |
| JS `gettext()`, the page global | discussion 239 calls, video 139, problem 82, annotatable 6, word_cloud 5 | the page's `djangojs` catalog (statici18n, built from `LOCALE_PATHS`) | no. No block set `i18n_js_namespace`, so `compile_xblock_js_messages` emitted nothing |

Roughly: Python strings emitted from block methods use the per-block catalog. Template strings in
half the blocks, and all JS strings, depend on the platform's own catalogs.

Later change: xblocks-core PR 336 (merged 2026-11-23) set `i18n_js_namespace` and added catalog URL
loading for the Video, Problem and Annotatable JS, with a fallback to the global `gettext`. It also
rendered `lti_form.html` with `i18n_service`. The Django-rendered templates of problem
(`render_to_string`, 4 call sites), video (`video.html`) and discussion
(`_discussion_inline.html`) still used the global translator after that PR.

## Why the extracted blocks looked translated without catalogs

The extracted blocks are aliased into the platform (`ProblemBlock = _ExtractedProblemBlock`, with
`__name__` patched), so the root module name is `xblock_problem` and so on. The service looks for
`conf/plugins-locale/xblock.v1/xblock_problem/`, finds nothing, and falls back to Django's global
translator. That translator had identical msgids from the `_BuiltIn*` sources still present in the
platform. The `USE_EXTRACTED_*_BLOCK` toggles all default to True, so this was the production path.

It follows that deleting a `_BuiltIn*` block removes its msgids from the platform's extraction.
After the next extraction and pull, any string that reaches the Django global translator or the
page's `djangojs` catalog goes untranslated unless something else supplies it.

Ways to make per-block catalogs reach the remaining channels:

* Platform: append `conf/plugins-locale/xblock.v1/<module>` directories to `LOCALE_PATHS`, as
  `plugins/settings/production.py` does for plugins. This covers Python and Django templates. It
  covers JS only if the JS strings are in a `djangojs` domain file, because Django's
  `JavaScriptCatalog` and statici18n read only `djangojs`.
* Blocks: render every template through `render_django_template(..., i18n_service=...)`, set
  `i18n_js_namespace`, and load the namespaced JS catalog in the block's JS. This is the pattern
  used by xblock-lti-consumer and drag-and-drop.
* Platform: give `XBlockI18nService` a per-string fallback chain
  (`translator.add_fallback(...)` with the Django translation for the language), so that a msgid
  missing from a per-block catalog still resolves from `conf/locale`.

## Per-block extraction in xblocks-core

The pattern comes from xblocks-extra. A single combined catalog for a multi-block repo cannot work,
because the platform matches catalogs by module name.

As merged in xblocks-core `78ff5a6` (PR 329):

* `make extract_translations` loops over each `src/xblock_*/` that has a `conf/` directory, runs
  `i18n_tool extract --no-segment` in it, `msgcat`s `djangojs.po` into `django.po`, and moves the
  result to `xblock_<name>/conf/locale/en/LC_MESSAGES/django.po` at the repo root.
* The root-level output location is what the openedx-translations monorepo job expects. It finds
  `conf/locale/en` directories, excluding `*/src/*`.
* openedx-translations lists `xblocks-core` in `allPythonMonorepos`, with nine `transifex.yml`
  resources at `translations/xblocks-core/xblock_<name>/conf/locale/`, `mode: onlyreviewed`.
* JS strings are merged into the `django` domain, matching xblocks-extra.

Catalog sizes when first extracted:

| Block | msgids | References: .py / .html / .js |
|---|---|---|
| problem | 215 | 180 / 13 / 21 |
| discussion | 131 | 11 / 17 / 207 |
| video | 129 | 63 / 16 / 63 |
| lti | 38 | 30 / 7 / 0 |
| word_cloud | 22 | 14 / 3 / 4 |
| annotatable | 15 | 4 / 6 / 6 |
| pdf | 15 | 11 / 3 / 0 |
| html | 12 | 11 / 0 / 0 |
| poll_question | 7 | 6 / 0 / 0 |

When the new resources went live, Transifex's translation memory filled them from the identical
platform msgids. Every catalog sampled on 2026-11-23 was 100% translated (`msgfmt --statistics` on
all nine blocks for es_419, ar, fr and ja). The only gaps were msgids that were new.

## Other things found along the way

* **The platform's own extraction was failing, as of 2026-11-23.**
  `translations/edx-platform/conf/locale/en/LC_MESSAGES/django.po` was last updated 2026-01-31.
  The nightly `python-translations (edx-platform)` job in openedx-translations failed at "extract
  translation source files" with `make: uv: No such file or directory`. The platform Makefile runs
  `uv run i18n_tool extract`, and the job installed `requirements/translations.txt` with pip and
  never installed uv. `continue-on-error: true` hid the failures. While the catalog is frozen,
  deleting platform source cannot remove msgids from it, so a local check that translations still
  work after a removal proves nothing about the next successful extraction.
* **Two more extraction breakages in the platform at that time.** xgettext failed on the vendored
  pdf.js wasm fallbacks under `common/static/js/vendor`. And `enmerkar`, the Babel `django`
  extractor used for the `wiki` step, was only a transitive dependency via `enmerkar-underscore`,
  which dropped it in 2.4.1.
* **`ProxyTransNode` leaks catalogs.** `xblock.utils.templatetags.i18n.ProxyTransNode` in XBlock
  6.3.5 mutates Django's cached translation. From the second render of a cached template node
  onward, the merged block catalog leaks into Django's global translation.
* **The problem block's Django app does two jobs.** `xblock_problem.capa` is a plugin Django app
  whose `static/` directory (`js/capa`, images, applets) is referenced via `{% static %}` and
  collected only through `AppDirectoriesFinder`. It cannot be dropped just because templates stop
  needing it.
