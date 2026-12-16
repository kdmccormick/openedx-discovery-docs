# CourseBlock settings that reference static assets

* **Discovered:** 2026-10-14
* **Checked against:** openedx-platform `2fa20d239f` (not recorded at the time; the commits given are the tips of the default branches on the discovery date)
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.

Course-level settings fields (`xmodule/course_block.py`) whose values are, or can be,
references to contentstore/GridFS assets.

These matter for the GridFS migration ([openedx-core#822](https://github.com/openedx/openedx-core/pull/822))
because they are a second class of asset reference, distinct from the `/static/` references
in XBlock OLX that ADR 0014's detection and dependency tracking are built on.

All of these files appear on the Studio Files page (the listing query filters only on
category `asset` vs `thumbnail` — there is no exclusion logic), but none are detected as
used: `_get_asset_usage_path` in `cms/djangoapps/contentstore/asset_storage_handlers.py:160`
only substring-matches `block.data` on the children of `vertical` blocks, and never reads
course-level settings.

| Setting | Notes |
|---|---|
| `course.course_image` | Bare **filename**, not a path (default `"images_course_image.jpg"`). Converted to an `asset-v1:` key at read time by `StaticContent.compute_location` in `openedx/core/lib/courses.py:36`. Denormalized into `CourseOverview.course_image_url`. |
| `course.banner_image` | Same mechanism, same default. Read via `course_image_url(course, 'banner_image')`; cached as `CourseOverview.banner_image_url`. |
| `course.video_thumbnail_image` | Same mechanism, same default. Cached as `CourseOverview.video_thumbnail_image_url`. |
| `course.certificates['certificates'][i]['signatories'][j]['signature_image_path']` | Full asset reference stored as a string (`/asset-v1:…` or legacy `/c4x/…`). Rendered by `lms/templates/certificates/_accomplishment-rendering.html:51`. The only one of these with a direct `contentstore().delete()` write path, via `certificate_manager._delete_asset()` (`cms/djangoapps/contentstore/views/certificate_manager.py:39`). |
| `course.pdf_textbooks[i]['url']` and `course.pdf_textbooks[i]['chapters'][j]['url']` | Passed through `replace_static_urls` by `lms/djangoapps/staticbook/views.py:51-62`, so **either** form works: `/static/foo.pdf` gets rewritten, a raw `asset-v1:` URL passes through unchanged. Studio's upload modal produces the latter. |
| `course.html_textbooks[i]['url']` / `[...]['chapters'][j]['url']` | Same shape and same `remap_static_url` treatment as `pdf_textbooks`. |
| `course.instructor_info['instructors'][i]['image']` | Documented in the field's own docstring (`xmodule/course_block.py:1010-1020`). Set via Studio Schedule & Details; consumed by `openedx/core/djangoapps/programs/utils.py:954` and the course-details REST API. Not traced to a rendering template, so whether it is live in the LMS UI is unconfirmed. |

## Deliberately excluded

- `course.textbooks` (image-based) stores an external `book_url` fetched over HTTP
  (`xmodule/course_block.py:123-149`), not a contentstore asset.
- `course.syllabus`, `discussion_link`, `social_sharing_url`, `end_of_course_survey_url` are
  external URLs by design.
- `course.cert_html_view_overrides['logo_src']`, `course.course_wide_js`,
  `course.course_wide_css` — these *can* hold an asset URL but normally hold external or
  branding URLs. Not confirmed in practice; grep real course data before relying on them.
- `course.static_asset_path` — not an asset reference but a resolution-mode switch. See below.

## Related: `static_asset_path`

Not a reference to an asset, but worth knowing about because it is a third asset-resolution
mode that bypasses GridFS entirely.

Defined in `xmodule/modulestore/inheritance.py:133` (an inherited field, not a CourseBlock
field proper), help text: *"Enter the path to use for files on the Files & Uploads page.
This value overrides the Studio default, c4x://."*

When non-empty it changes what `/static/` means for the whole course. In
`common/djangoapps/static_replace/__init__.py:199`, the branch that rewrites `/static/foo.png`
into a contentstore asset URL is guarded by `(not static_asset_path) and course_id` — so a
course with `static_asset_path` set falls through to the filesystem branch, resolving
`/static/` against `static_asset_path or data_directory` under Django staticfiles instead.

`openedx/core/lib/courses.py:22-30` has the matching branch for course images.

It is set automatically by the XML importer when a course is imported **without** static
files: `xmodule/modulestore/xml_importer.py:427` sets `static_asset_path = data_dir` when
`do_import_static` is false.
