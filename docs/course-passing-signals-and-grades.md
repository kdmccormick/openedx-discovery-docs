# Course passing signals, persisted grades, and program certificates

* **Discovered:** 2026-11-10
* **Checked against:** openedx-platform `d3a86602dcf`, openedx-events 11.2.0, credentials `5988d6cb`, platform-plugin-aspects `3ec2fe9`
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.
* **Method:** read from code by a research agent. Claims marked "spot-checked" were re-verified by hand.

Paths are relative to openedx-platform unless prefixed. `G/` means `lms/djangoapps/grades/`.

See also [How a passing course grade can become not-passing](how-a-passing-grade-un-passes.md).

## Headline

The passing signals are level-triggered and best-effort. They are not transition events. Several
real paths change or remove a learner's pass state without firing them.

## Signals and events

| Name | Kind | Defined | Notes |
| --- | --- | --- | --- |
| `COURSE_GRADE_CHANGED` | Django | `openedx/core/djangoapps/signals/signals.py:10` | Every recalculation, send_robust |
| `COURSE_GRADE_NOW_PASSED` | Django | same, :30 | Every recalculation while passing. Uses `.send` |
| `COURSE_GRADE_NOW_FAILED` | Django | same, :37 | Every recalculation while not passing, including learners who never passed. Uses `.send` |
| `COURSE_GRADE_PASSED_FIRST_TIME` | Django | `G/signals/signals.py:113` | Once per grade row, when `passed_timestamp` is first set |
| `COURSE_GRADE_PASSED_UPDATE_IN_LEARNER_PATHWAY` | Django | same, :114 | Older unrelated "learner pathway" concept. No receiver. Name collision to be aware of |
| `COURSE_PASSING_STATUS_UPDATED` | openedx-event | `openedx_events/learning/signals.py:399` | Payload is is_passing, user, course. No grade. Sent by a receiver of the two Django signals, so same every-recalculation semantics |
| `CCX_COURSE_PASSING_STATUS_UPDATED` | openedx-event | same, :412 | CCX keys only. The non-CCX event is not sent for CCX |
| `PERSISTENT_GRADE_SUMMARY_CHANGED` | openedx-event | same, :202 | Every persisted update. Carries percent, letter, passed_timestamp |

All of it fires from one place, `CourseGradeFactory._update`, `G/course_grade_factory.py:152-210`.
No comparison with previous state and no de-duplication. Spot-checked.

Because NOW_PASSED and NOW_FAILED use `.send`, a receiver that raises stops later receivers and
propagates into the grade task. openedx-events default to send_robust, so a failing receiver
there is logged and the event is lost with no retry.

Event bus: the passing-status event is only produced when `BADGES_ENABLED`.

## What triggers recalculation

Four paths call `CourseGradeFactory().update`, and all fire the signals:

* A score event for one learner: problem submission, ORA, subsection override, gradebook edit,
  instructor reset. Goes through the celery task `recalculate_subsection_grade_v3`, which has
  `max_retries=2`. After that the update is simply missing until the next trigger.
* Enrollment track or cohort change, for a learner who already has a grade row.
* Grading policy change in Studio: `compute_all_grades_for_course`, all enrollments including
  inactive ones.
* Management commands `compute_grades` and `recalculate_learner_grades`.

Reads never recalculate and never fire signals. That covers the REST API, grade reports, the
gradebook and the progress page.

Grading policy changes:

* The regrade is delayed by an hour and rate limited to 900 tasks per hour.
* It is skipped entirely when the waffle switch `grades.disable_regrade_on_policy_change` is on,
  or when grades are frozen.
* Only Studio's grading settings send `GRADING_POLICY_CHANGED`. Course import does not.
* The task is enqueued from CMS and by default lands on a CMS queue. Inference: receivers
  registered only in LMS would not run there. `openedx_catalog` and `openedx_learning` are in
  CMS `INSTALLED_APPS`; the grades and certificates apps are not.

Content republish triggers nothing. Stored grades go stale until the learner's next score event,
and then only the touched subsection is re-derived.

## Persisted grades

`PersistentCourseGrade`, `G/models.py:551-590`.

* No stored passed boolean. On read, passed means `letter_grade != ''`,
  `G/course_grade_factory.py:147`. Spot-checked.
* `passed_timestamp` is set the first time the learner passes and never cleared. It means
  "first passed", not "passing now". Spot-checked.
* A row is not guaranteed for an enrolled learner. It appears after the first score event or a
  bulk compute.
* Reading with no row returns a zero grade with passed False. One indexed query, no modulestore.
* Persistent grades are always on. The enable flag was removed in 2022.
* `read` never checks the stored policy hash or course version against the current course.
* The Progress page recomputes from visible grades only, so the learner can see a different
  number than the stored one that drives signals.

Three notions of "passed" therefore exist: stored letter grade non-empty, stored percent compared
with the current lowest passing cutoff, and the Progress page's recomputation.

## Reading pass state

* One user, one course: `CourseGradeFactory().read(user, course_key=key).passed`. One query.
* Many users, one course: `prefetch_course_grades` plus `iter`. One query per course.
* One user, many courses: no purpose-built function. `get_recently_modified_grades` can be bent
  to it. A small `get_passing_status(user_ids, course_keys)` would be a sensible addition.

## How a library such as openedx-core can react without importing the platform

1. Receive openedx-events in process. openedx-core already depends on openedx-events.
2. Platform-side glue that calls the library's `api.py`. Fresh precedent: `G/tasks.py:18`
   imports `roll_up_competency_statuses` from `openedx_learning.api` and wraps it in a celery
   task. Spot-checked.
3. Plugin signal config with string signal paths, as the credentials app and Aspects do.
4. Event bus. Unnecessary in process.

Reading grades needs the platform regardless, so glue or an injected provider is unavoidable.

## Edge cases

* Audit learners get the passing signals. Mode filtering is the consumer's job.
* Grade freeze: only with course waffle flag `grades.enforce_freeze_grade_after_course_end`,
  after course end plus 30 days. Default off in code. When frozen, no recalculation and no
  signals at all. Spot-checked.
* Unenrollment: nothing fires and the grade row stays.
* Support "course reset", `lms/djangoapps/support/tasks.py:112-128`: deletes state with signals
  suppressed, then deletes the grade row. A passing learner silently becomes "no row".
  Spot-checked.
* Retirement: the grades app does nothing. A certificate storing a learner name needs its own
  retirement handling.
* Staff who answer problems get grade rows and passing signals whether enrolled or not.
* Bulk regrades fire a signal for every enrollment in the course. A receiver must be cheap and
  idempotent.

## How program certificates detect completion

* Detection is in the LMS, driven by course certificates, not grades.
  `openedx/core/djangoapps/programs/signals.py:23-46` reacts to `COURSE_CERT_AWARDED` and queues
  `award_program_certificates`, which re-evaluates every program for that user, diffs against
  what Credentials already holds, and posts the difference. Idempotent. Ten retries with backoff.
* Signals handle the normal flow, and a repair command exists anyway: `notify_credentials`.
* Revocation: `COURSE_CERT_REVOKED` queues `revoke_program_certificates`. In Credentials it is a
  status flip on the same row, and re-award reuses the row and UUID.
* `UserCredential` stores only a link to the config, username, status, UUID and timestamps.
  Name, program title, organisations, date and signatories are rendered live. Signatories hang
  off the certificate configuration.
* Email: optional, sent by Credentials through edx-ace, only on first creation, and failures
  cannot block issuance.

## Events, Aspects and email

* `platform-plugin-aspects` contains no reference to certificates or credentials and consumes no
  grade or certificate events.
* Unverified, since event-routing-backends was not available: Aspects gets learner events from
  tracking logs through xAPI transformers.
* No pathway or generic credential event exists in openedx-events.
* edx-ace message types and templates live in the platform. The only achievement-type email
  today is the Credentials program completion message.

## Where a consumer that only listens for passing signals goes wrong

Misses a pass:

1. Passes that predate the consumer. Existing passes produce no signals.
2. A lost grade task after two retries, or a receiver exception.
3. A policy change with regrading disabled, frozen grades, a non-Studio route, or possibly a CMS
   worker.
4. A pass in a CCX arrives under a different key and event.

Misses a loss:

5. Support course reset.
6. Frozen grades or disabled regrading when a policy change should fail a learner.
7. Unenrollment from the course.
8. Course certificate invalidation, for example a rejected proctored exam. This does not change
   the grade.
