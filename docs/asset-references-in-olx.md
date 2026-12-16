# Asset references in OLX

* **Discovered:** 2026-09-30
* **Checked against:** openedx-platform `3108933fd1`, openedx-core `da6e5f9dc5` (not recorded at the time; the commits given are the tips of the default branches on the discovery date)
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.

How media files are referenced from component OLX, today and as proposed by ADR 14.

| Reference kind | Course (today) | Library (today) | ADR 14 (proposed) |
|---|---|---|---|
| Component-local | Not possible | `/static/foo.png`, `/static/bar/foo.png` | `oex-asset:/foo.png`, `oex-asset:/bar/foo.png` ² |
| Cross-component | Not possible | Not possible ¹ | `oex-asset:code/foo.png`, `oex-asset:code/bar/foo.png` ² ³ |
| Course-wide | `/static/foo.png`, `/static/bar/foo.png` ⁴ | Not possible | `oex-asset:code/foo.png`, `oex-asset:code/bar/foo.png` ⁵ |
| Global | `https://…/bar/foo.png` | `https://…/bar/foo.png` | `https://…/bar/foo.png` ⁶ |

## Notes

¹ Only reachable by hardcoding an absolute asset-server URL — `/library_assets/component_versions/<version-uuid>/…` (pinned to one version, breaks on every edit) or `/library_assets/blocks/<usage-key>/…` (draft only). Neither is rewritten or tracked.

² Per the ADR, `{path}` "may contain slashes, and must be percent-encoded as any URL path is."

³ `code` is the target **File component**'s `component_code` (ADR 13), not an arbitrary component. Recorded as a `FileComponentLink` + `PublishableEntityVersionDependency` on the referencing `ComponentVersion`.

⁴ Subdirectories are accepted in the reference and preserved in the tarball, but **not** in the namespace: `compute_location` flattens `/` → `_`, so `/static/bar/foo.png` and `/static/bar_foo.png` are the same asset (`…block@bar_foo.png`). Import applies the same flattening, so nested files land flat in the contentstore.

⁵ Course-wide stops being a distinct namespace and collapses into cross-component. Migrated files get a `legacy_path` so `/static/foo.png` and `asset-v1:…` keep resolving, served from a shared `…/legacy/foo.png` namespace so relative links among them survive. ADR 13 derives `component_code` from the filename with subdirectories dropped, which the ADR flags as an unresolved collision for nested legacy files — the same nesting that ⁴ already merges.

⁶ Unchanged for external URLs. Editors de-reference a pasted full URL to `oex-asset:` only when it points into the same learning package.

Library component-local is the one cell where nesting is preserved intact all the way down — `ComponentVersionMedia.path` stores `static/bar/foo.png` verbatim, and the backup format round-trips `static/other/subdirectory/hello.html`.

## Sources

- `common/djangoapps/static_replace/__init__.py` — the `/static/` matcher and rewriting
- `common/djangoapps/static_replace/services.py` — `ReplaceURLService`, which mode applies
- `xmodule/contentstore/content.py` — course asset keys, `/` → `_` flattening
- `xmodule/modulestore/xml_importer.py` — course import of `static/`
- `openedx/core/djangoapps/xblock/runtime/openedx_content_runtime.py` — component asset lookup
- `openedx/core/djangoapps/content_libraries/urls.py` — asset-server routes
- `openedx-core: docs/openedx_content/decisions/0005-serving-static-assets.rst`
- `openedx-core: docs/openedx_content/decisions/0014-referencing-assets.rst` (a draft at the time, not yet merged)
