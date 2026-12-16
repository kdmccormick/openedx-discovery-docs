# How a passing course grade can become not-passing

* **Discovered:** 2026-12-04
* **Checked against:** openedx-platform `b983a042f5`, docs.openedx.org `d458b7e9`, XBlock 6.3.5, edx-proctoring 6.4.0, ora2 7.1.3
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.
* **Method:** read from code by a research agent. Claims marked "spot-checked" were re-verified by hand.

Paths are relative to openedx-platform. `G/` means `lms/djangoapps/grades/`. Builds on
[Course passing signals, persisted grades, and program certificates](course-passing-signals-and-grades.md).

## The mechanism that explains almost everything

* A learner's own score event recomputes exactly one subsection from current content, then
  re-aggregates the course grade from the stored rows of every other subsection.
  `G/signals/handlers.py:259-265`, `G/course_grade.py:309-314`. Spot-checked.
* A subsection with no stored row counts as zero earned over its current possible.
  `G/subsection_grade_factory.py:49-52`. Spot-checked. `min_count` padding in the grader can
  absorb this.
* Iteration is over the learner's current effective structure, so a deleted or hidden subsection
  drops out and a newly released one drops in.
* Cutoffs and grader come live from the course at recompute time.
* For a problem the learner has attempted, the stored possible score wins over current content:
  "they're still graded on what was possible when they tried the problem". `G/scores.py:179-182`.
  Spot-checked.
* There is no staleness check. Stored course version, edit timestamp and policy hash are written
  and emitted but never compared with the current course. Verified by grep only.
* Forced regrades recompute every subsection: grading policy change, cohort change, enrollment
  mode change, management commands. So a forced regrade applies all accumulated drift at once.

Net: a stored pass is neither frozen nor continuously correct. A learner who has finished and
gone quiet keeps the pass through most content edits. A learner who is still active, or who
changes cohort or mode, can flip because of edits they never saw.

## Categories

| Category | Examples | Stored grade changes | Fail signal |
| --- | --- | --- | --- |
| 1. Grading policy edit in Studio | Cutoffs, assignment type weights, min count, drop count, add or delete a type, subsection "Grade as" | About an hour later, every enrollment including inactive | Yes |
| 2. Policy changed by another route | Course import, generic field save of `graded` or `format` | Lazily, learner's next score event in the course | At that time |
| 3. Course structure edit | Graded subsection added, deleted, set staff-only or group-restricted | Lazily, next score event anywhere in the course | At that time |
| 4. Edit inside a subsection | Problem added, deleted, re-weighted | Lazily, next score event in that subsection | At that time |
| 5. Problem definition edit | Answer key changed, max points changed | Never without rescore or resubmission | No |
| 6. Scheduled release | A graded subsection's start date passes | Lazily, next score event in the course | At that time |
| 7. Learner's own action | Resubmit a multi-attempt problem with a worse answer, press Reset | Within seconds | Yes if below cutoff |
| 8. Staff action on one learner | Delete state, plain rescore, problem score override, gradebook or CSV subsection override, ORA override or cancel, exam attempt rejected or reset | Within seconds | Yes if below cutoff |
| 9. Learner's effective outline changes | Cohort move, enrollment mode change | Immediately, full forced regrade | Yes if below cutoff |
| 10. Outline change with no trigger | Team, random experiment group, `group_access` edits | Lazily as in 3 and 4 | At that time |
| 11. Scoring XBlock uninstalled or disabled | Entry point gone, or disabled in `XBlockConfiguration` | When that subsection is next recomputed. Never, if it was the subsection's only scored block | At that time |
| 12. Operator action | `compute_grades`, `recalculate_learner_grades`, support course reset | When run. Reset deletes the rows | Commands yes. Reset no |

Things that do not un-pass: reset attempts only, due date changes and extensions, moving a
subsection, unenrollment, retirement, "rescore only if score improves".

Details worth keeping:

* Category 1: the handler waits 3600 seconds and holds a one-hour lock per course. Skipped when
  `grades.disable_regrade_on_policy_change` is on or grades are frozen. Course flag
  `grades.MATERIAL_RECOMPUTE_ONLY` suppresses it for cosmetic edits.
  `cms/djangoapps/models/settings/course_grading.py`.
* Category 7: a problem publishes its latest score by default, `xmodule/capa_block.py:1816`.
  Other grading methods exist and were not read in detail.
* Category 8: exam rejection through edx-proctoring zeroes the exam subsection only when course
  flag `grades.rejected_exam_overrides_grade` is on. The event-bus handler for edx-exams does it
  without checking the flag, `G/signals/handlers.py:332-354`. Both invalidate the course
  certificate directly.
* Category 9: with content type gating, moving verified to audit appears to keep gated problems
  in the denominator. Inferred from the transformer code, not exercised.
* Category 11: the runtime loads `HiddenBlock`, which has `has_score = False`. Takes effect after
  a process restart even without a publish. Nothing re-collects block structures on uninstall.
* Grade freeze works the other way: while frozen nothing recomputes, and events during the freeze
  are lost, not replayed.

## What existing features do when a learner flips

| Feature | Behaviour |
| --- | --- |
| Course certificate | Follows the grade. Marked not-passing unless the learner is on the allowlist |
| Program certificate | Follows. Revoked when the course certificate is |
| Subsection prerequisite gating | Follows. Milestone removed |
| Credentials grade sync | Follows |
| Credit eligibility | Sticky. "Do not allow a student who has earned eligibility to un-earn eligibility", `openedx/core/djangoapps/credit/api/eligibility.py:229`. Spot-checked |
| Prerequisite-course milestone | Sticky. Granted on certificate award, no removal found |
| Entrance exam milestone | Sticky |
| `passed_timestamp` and the passed-first-time signal | Sticky, set once |
| Enterprise | Listens for passed only. Inferred sticky |

## What the docs say

Very little. No page describes what happens to a learner who drops below passing, or to their
certificate. Passages found, all under `source/educators/`:

* `how-tos/data/manage_learner_grades.rst:67`: "Any changes that you make to the course grading
  policy, to graded subsections, or to graded components after the course begins will affect
  learners' grades". Advises announcing changes. No mechanics or timing.
* `references/course_development/modifying_released_problem.rst`: after a problem is changed,
  "existing learner information for that problem is not automatically updated". Then: "If you
  change the points setting for the problem in Studio, however, existing scores update when the
  learner's Progress page is refreshed." The code suggests that second claim is about the
  Progress page's own recomputation, not the stored grade.
* `how-tos/data/manage_learner_grades.rst:359`: a plain rescore "might decrease the learner's
  score", and "Rescore Only If Score Improves" exists to avoid that.
* `how-tos/grading/set_grade_range.rst:63`: a learner qualifies for a certificate "by earning any
  grade over the F, or Fail, threshold".
* `references/proctored_exams/rpnow_proctored_exam_report.rst:102`: an unsatisfactory review
  means the learner "automatically receives a score of 0 for the exam".
* `references/advanced_features/guidelines_modifying_group_configuration.rst`: when an experiment
  group is removed, completed problems in it "do not count toward their grades".
* `concepts/advanced_features/about_cohorts.rst:43`: do not change cohort assignment after the
  course begins. No mention of grades.
* `how-tos/course_development/exercise_tools/Manage_ORA_Assignment.rst:191`: grades freeze 30 days
  after course end. The code has this off by default.

Not documented at all: the one-hour delayed regrade, lazy application of content edits, the
effect of a cohort or mode change on grades, a certificate being withdrawn when a grade drops,
and scheduled releases lowering a grade.
