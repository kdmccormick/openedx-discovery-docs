# Problem block: front-end delivery routes and e2e test coverage

* **Discovered:** 2026-10-16
* **Checked against:** end-to-end-tests `e5facc0037`, xblocks-core `e2bffe83ee` (not recorded at the time; the commits given are the tips of the default branches on the discovery date)
* **Written by:** Claude; the model version was not recorded at the time. Edited for publication by Claude Fable 5.2 on 2026-12-16.

Scope: [openedx/end-to-end-tests](https://github.com/openedx/end-to-end-tests), compared with what the extracted
ProblemBlock in `xblocks-core/src/xblock_problem` supports and what the
[Open edX problem docs](https://docs.openedx.org/en/latest/educators/navigation/components_activities.html) describe.
Specs under `tests/studio/xblocks-core/` were on the `kdmccormick/xblocks-core` branch of end-to-end-tests, not on `main`.

**Summary:** grading and instructor tooling are covered well. The Problem block as a learner-facing component is not: nearly every test uses a one-question problem with default settings, answered through a direct API call rather than the browser. Nothing exercises the Studio problem editor, hints, Show Answer, Reset, Save, or any learner-affecting setting. Those browser-side paths (JS + templates) are exactly what the xblocks-core restructure ([xblocks-core#244](https://github.com/openedx/xblocks-core/pull/244)) moves.

## What counts as a ProblemBlock

Everything under `<problem>` in the source is one of 15 response types:

| Group | Response types |
|---|---|
| Simple editor (docs: full support) | `multiplechoiceresponse` (single select), `choiceresponse` (checkboxes), `optionresponse` (dropdown), `numericalresponse`, `stringresponse` (text input) |
| Advanced, supported | `formularesponse` (math expression), `customresponse` + `loncapa/python` (custom Python-graded), `customresponse` + `jsinput` (custom JavaScript) |
| Advanced, unsupported / legacy | drag-and-drop v1, chemical equation (both via `customresponse`), `schematicresponse`, `imageresponse`, `annotationresponse`, `choicetextresponse`, `coderesponse` (XQueue external grader), `truefalseresponse`, `symbolicresponse`, `externalresponse` |

**Not ProblemBlocks** (separate XBlock types that look like problems to authors): drag-and-drop v2, ORA, LTI, poll, survey, word cloud.

## Covered today

| Area | Coverage | Specs |
|---|---|---|
| The 5 simple types | Authored via API; correct and incorrect answers graded via API | `tests/studio/components/problems.spec.ts` |
| Custom Python-graded | Correct / incorrect grading (`@codejail`) | `tests/studio/unit/python-grader.spec.ts` |
| Browser submission | One multiple-choice problem, asserting correctness markup; demo-course problems answered for completion/progress | `tests/studio/xblocks-core/problem.spec.ts`, `unit-completion`, `progress`, `course-completion` |
| Grades and progress | Graded subsections, passing grade → certificate, score-gated prerequisites, conditional on "attempted" | `outline/grading`, `certificate`, `outline/gating`, `advanced-modules` |
| Instructor actions | Single learner: rescore, score override, reset attempts, delete state. All learners: rescore, reset attempts | `grading-single-learner`, `grading-all-learners` |
| Reports and analytics | `problem_grade` and `problem_responses` reports; Aspects problem charts; in-context metrics | `data-downloads`, `aspects/*`, `in-context-metrics` |
| Content movement | Copy/paste, library add/search/filter/reuse, legacy library import | `clipboard`, `library/*` |

## Gaps

### 1. Learner actions in the browser
- Only one test submits through the UI and checks correctness markup.
- Never exercised: Show Answer, Reset, Save, the hint button, re-render after reload, running out of attempts.
- `ProblemBlock.revealAnswer()` exists but no spec calls it.
- `src/config/selectors/capa.ts` has no hint, reset or save selectors (though `docs/findings.md` DEMO-002 says the hint anchors live there).

### 2. Settings that change learner behaviour
No end-to-end coverage of:
- max attempts reached → problem closed
- weight (beyond the OLX surviving a round trip)
- Show Answer: 12 modes, including "after N attempts"
- show correctness
- randomization (`always`, `onreset`, `per_student`)
- show reset button
- time between attempts
- grading method (`last_score`, `first_score`, `highest_score`, `average_score`)
- due date and grace period (late-submission grading is a `test.fixme` in `tests/studio/settings/grading.spec.ts`)

### 3. Hints and feedback
Not tested at all:
- demand hints (`<demandhint>`)
- per-choice and compound hints (`<choicehint>`, `<compoundhint>`)
- targeted feedback
- `<solution>`
- partial credit: checkbox `EDC` / `halves`, multiple-choice `points`, numerical `close` / `list`, custom `grade_decimal`

### 4. Problem shape
Every authored problem has one response with one input. Not tested:
- several questions in one problem
- several inputs per question
- shuffled answers and answer pools
- `additional_answer`
- regex text answers (`type="ci regexp"`)
- numerical tolerance

### 5. Advanced and exotic types
- No authored tests for math expression or custom JavaScript, the two docs-supported advanced types.
- None for chemical equation, circuit schematic, image mapped input, annotation, choice-with-text, or XQueue external grading.
- Custom JavaScript appears only in the demo course, where `course-completion` cannot drive it (recorded as a known gap).

### 6. Studio problem editor
- No problem editor page object exists; tests write OLX through the API.
- Untested: the simple editor, advanced OLX editor and markdown editor; editing settings; save and cancel; preview; switching between editors.

### 7. Smaller gaps
- Masquerading as a learner on a problem.
- MathJax rendering assertions (a known finding, PLAT-011, but no assertion).
- CAPA templates loading without `TemplateDoesNotExist` (largely covered by gap 1 once filled).
- Problem state created on the prior release still grading after upgrade.

## How the Problem block's front end reaches the browser

After [#244](https://github.com/openedx/xblocks-core/pull/244), the Problem block's front end reaches the browser by three independent routes, and each can break on its own:

| | Route | What travels it | Breaks if… |
|---|---|---|---|
| A | **XBlock resource bundle** | `ProblemBlockDisplay.js` / `.css` (webpack: `display.js` controls, `imageinput.js`, `schematic.js`, `collapsible.js`), built into `src/xblock_problem/public/` and served via `runtime.local_resource_url` | the npm build was skipped, `public/` is missing from the wheel, or a runtime (LMS, Studio preview, Learning Core library preview) serves resource URLs differently |
| B | **Django collectstatic** | `capa/static/js/capa/**` (`formula_equation_preview.js`, `jsinput.js`/`jschannel.js`, `chemical_equation_preview.js`, `drag_and_drop.js`, …), referenced as `STATIC_URL + "js/capa/…"` | `xblock_problem.capa` isn't registered as a Django app (plugin entry points), collectstatic didn't pick it up, or the files aren't in the wheel |
| C | **Django templates** | CAPA input-type and problem templates, found through the same `CapaAppConfig` registration | same as B (`TemplateDoesNotExist`) |
