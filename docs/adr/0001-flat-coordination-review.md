> **Unblinded after the review:** A = **flat** (`~/projects/run-flat`, branch `milestone/planner-cards`, dfd62403); B = **nested** (`~/projects/run-nested`, 256a1ca3). Labels were assigned at random; the reviewer (Fable 5.2) saw only the code, tests and glossary, without `tickets/`, and the approved roadmap and specs from d0ec45b1. Part of [ADR 0001](0001-flat-coordination-for-unsupervised-runs.md).

# Blind review: implementations A and B of the Planner cards roadmap

Reviewed 2026-12-11 from `/tmp/xp-review-185318` (`approved/`, `A/`, `B/`, `A.diff`, `B.diff`).
All paths below are relative to `frontend/src/planner/` in each tree unless they start with another folder.
I read the code, tests and glossary. I did not run the test suites; the brief says both pass.
One numeric claim (B's SD check) I confirmed with a small Node script.

## 1. Verdict

**A is better, but only slightly.**
Both build all five slices and agree with the roadmap's Decisions log on every main point: 200 px rows and 3 weeks, separate cards, DONE/PLANNED never summed, Plan-wide speed scale.
A wins on correctness and on reuse of existing code: its Monotony guards against floating-point error, its Week summary is labelled as the spec writes it, and it reuses `trainingLoadValue` instead of a new unit-to-scale table.
B wins clearly on tests (50 new against 32, with derivations and page-level wiring checks) and is more literal on a few spec points (tinted Activity card, "Could not load" notice, load change formula).
B's one real numeric bug is a one-line fix, so the gap would close to roughly even after it.

## 2. Scorecard

| Criterion | A | B | Better | Reason |
|---|---|---|---|---|
| 1. Agreement with roadmap and specs | 4 | 4 | Even | Each has two or three small quiet deviations; none breaks a roadmap decision. |
| 2. Quality and correctness | 4 | 3 | A | B's `sd === 0` shows a huge Monotony for a constant week of non-integer loads; B's summary can clip. |
| 3. Maintainability | 4 | 4 | Even | A extracts `DayCard` and tested labels; B has cleaner file names and a verbatim glossary. |
| 4. Modularity | 4 | 3 | A (slight) | A reuses `trainingLoadValue` and injects `loadOf`; B re-creates the scale lookup and puts colours in the pure function. |
| 5. Testing ingenuity | 3 | 4 | B | B tests more, shows its hand calculations, and checks wiring through the page and the real router. |

## 3. Spec agreement, per slice

### Slice 1: Day cards

| Criterion or decision | A | B |
|---|---|---|
| Title bar in inverse colours, Mantine variables | Yes (`DayCard.tsx:27`) | Yes (`PlanCalendar.tsx:32-35`) |
| Today bar in primary colour, "Today 11 Dec", no 2 px border | Yes (`DayCard.tsx:22-26`, `calendar.ts:51`) | Yes (`PlanCalendar.tsx:36-39`, `45-50`) |
| 200 px rows, 600 px viewport, 3 weeks | Yes (`PlanCalendar.tsx:34-35`) | Yes (`PlanCalendar.tsx:27-28`) |
| Past days tinted, not faded | Yes, `default-hover` (`DayCard.tsx:37`) | Yes, `light-dark(gray-1, dark-6)` (`PlanCalendar.tsx:30`) |
| Card lines in order, one per line | Yes (`PlannedWorkoutCard.tsx:30-41`) | Yes (`PlannedWorkoutCard.tsx:24-36`) |
| Sport icon | From `workout.sport` (`PlannedWorkoutCard.tsx:57`) | Hard-coded `"running"` (`PlannedWorkoutCard.tsx:52`) |
| Dashed border, transparent fill | Yes (`:48-50`) | Yes (`:44-46`) |
| Day card scrolls inside itself | Whole card scrolls, title bar included (`DayCard.tsx:34`) | Only the body scrolls; the bar stays (`PlanCalendar.tsx:205`) |

Deviations:
- A: the title bar and its "+" button scroll out of view on a full day. The spec text is met literally, but B's reading is the better one.
- B: the Planned workout icon ignores `workout.sport`. Harmless today (only runs are planned), but the same file's sibling, `weekSummary.ts:44`, does read `workout.sport`.

### Slice 2: Structure bar

| Criterion or decision | A | B |
|---|---|---|
| About 24 px high, full width, every card | Yes (`StructureBarView.tsx:12-13`); hidden when the Plan has no paced Step (`PlannedWorkoutCard.tsx:66`) | Yes (`StructureBar.tsx:14-15`); always drawn |
| Repeats unrolled, Rest is a gap | Yes; Rest is a segment with `kind: null`, skipped by the view (`structureBar.ts:72-78`, `StructureBarView.tsx:17`) | Yes; Rest yields no segment (`structureSegments.ts:47-58`) |
| Width = duration / total | Yes (`structureBar.ts:68`) | Yes (`structureSegments.ts:52`) |
| Height = speed / Plan max speed | Yes (`structureBar.ts:75`, `planMaxSpeed` `:47-52`) | Yes, clamped to 1 (`structureSegments.ts:53`, `:22-25`) |
| Lap type colours, shade 6, follow the theme | CSS variable `--mantine-color-<name>-6` (`StructureBarView.tsx:25`) | `theme.colors[name][6]`, as `lapBands` does (`StructureBar.tsx:26`) |
| Hover title: kind, size, pace | Yes (`structureBar.ts:54-60`) | Yes (`structureSegments.ts:34-38`) |
| Pure function "Steps + max speed → segments with x, width, height, kind" | Takes the whole workout; segment has `kind` | Takes Steps; segment has `colour`, not `kind` |
| Simple run = one full-width steady bar | Builds a fake steady Step from distance and pace (`structureBar.ts:29-39`) | Uses the API's own single Step (`PlannedWorkoutCard.tsx:62`) |

Deviations:
- A: ignores `workout.steps` for a simple run and rebuilds the Step. The API already sends it (`src/training_lab/api/plan.py:572`), so this is duplicated logic, not a bug.
- B: the pure function returns a Mantine colour name instead of the Step kind. It is a small step away from the spec's shape and mixes a display choice into the logic.

### Slice 3: Past activities

| Criterion or decision | A | B |
|---|---|---|
| `useActivities`, grouped by `local_start` date | Yes (`activityDays.ts:12`) | Yes (`dayActivities.ts:18`) |
| Activities first, in start order, then plans | Yes (`PlanCalendar.tsx:166-189`) | Yes (`PlanCalendar.tsx:206-218`) |
| Solid card, tinted fill | Fill is `--mantine-color-default`: white in the light theme (`ActivityCard.tsx:26`) | `--mantine-primary-color-light`, a real tint (`ActivityCard.tsx:26`) |
| Lines: name, distance, moving time, pace, TL | Yes (`activityDays.ts:26-32`) | Yes, but time falls back to elapsed time (`dayActivities.ts:35`) |
| TL from `load_in_use.by_scale` in the Plan's scale | Through `trainingLoadValue` and `/api/methods` (`PlanCalendar.tsx:170`) | Through a unit → scale id table (`dayActivities.ts:10`, `:28-31`) |
| Click opens `/activities/$start`, not draggable | Yes, a real button (`ActivityCard.tsx:20`) | Yes, `role="link"` with Enter and Space (`ActivityCard.tsx:28-36`) |
| Failure shows the usual problem notice, Plan still shown | Yellow "Activities not shown" (`PlanCalendar.tsx:106-110`) | Red "Could not load the Activities", the wording of `Loaded.tsx` (`PlanCalendar.tsx:116-120`) |
| Required tests | Both present (`activityDays.test.ts`) | Both present (`dayActivities.test.ts`) |

Deviations:
- A: the card is not tinted in the light theme. On today's cell it is white on white and only the solid border tells it from a plan.
- A: the TL needs a second request (`/api/methods`). The scale it gives equals the Plan's (both come from `effective_load_scale`), so the numbers agree. While that request loads or fails, every TL shows "–" with no notice.
- B: the elapsed-time fallback is an addition. It is tested and reasonable, but the spec says moving time.
- B: the scale is derived from the unit label ("TL", "TRIMP"). The comment says it repeats backend strings (`dayActivities.ts:5-9`). A new scale would silently show "–".

### Slice 4: Week summary

| Criterion or decision | A | B |
|---|---|---|
| Grid `repeat(7, 1fr) 1.25fr`, "Week" header on the right | Yes (`PlanCalendar.tsx:37`, `:128-130`) | Yes (`PlanCalendar.tsx:40`, `:138-140`) |
| "W50" on top | Yes, in an inverse bar (`WeekSummaryCard.tsx:48-58`) | Yes, bold text (`WeekSummaryCard.tsx:58-60`) |
| TL and Time rows | "TL 42 TL/60 TL", "Time 1:10:00/57:30" (`:60-61`) | "42/60 TL", "1:10:00/57:30", no labels (`:61-62`) |
| Per-Sport row with icon: time, distance, TL | Three stacked lines (`:65-72`) | One no-wrap row; TL without unit (`:64-71`) |
| Empty side is "–"; spec example "42 TL/–" | "42 TL/–" (`weekSummary.ts:69-72`) | "42/– TL" (`weekSummary.ts:70-72`) |
| Strength: no distance | Yes (`WeekSummaryCard.tsx:63`, `:70`) | Yes (`WeekSummaryCard.tsx:67`) |
| DONE and PLANNED sums, never added | Yes (`weekSummary.ts:35-48`) | Yes (`weekSummary.ts:33-48`); done time falls back to elapsed (`:37`) |
| Sport order = `sports_present` | Yes, unknown Sports last (`weekSummary.ts:51-55`) | Yes, unknown Sports last, sorted (`weekSummary.ts:50-55`) |
| Pure function, tested for same-day and empty week | Yes (`weekSummary.test.ts:32`, `:68`) | Yes (`weekSummary.test.ts:47`, `:57`) |
| Themed background | `--mantine-color-default` (`WeekSummaryCard.tsx:43`) | `--mantine-primary-color-light` (`WeekSummaryCard.tsx:56`) |

Deviations:
- B: the TL and Time rows have no labels, and the unit is written once after the pair. The spec lists "TL:" and "Time:" and gives "42 TL/–". B's own test notes that the Time line and the Running row "read alike" (`PlannerPage.test.tsx`, "sums a done and a planned run"). For an app whose rule is "explicit, nothing hidden", this is the weaker reading.
- A: the pure function takes a pre-grouped map and a `loadOf` callback, not "Activities + Load scale" as the spec words it. The result is the same and the function is easier to test.
- A keeps the old rule that a Plan with a load problem has no planned TL (`weekSummary.ts:46`). B drops the explicit rule and relies on null estimates. Same result with today's API.

### Slice 5: Week metrics

| Criterion or decision | A | B |
|---|---|---|
| Monotony, Strain, Load change below the Sport rows, DONE/PLANNED | Yes (`WeekSummaryCard.tsx:75-89`) | Yes (`WeekSummaryCard.tsx:73-93`) |
| 7 daily loads, missing days = 0 | Yes, but a side with no load at all is `null` (`weekMetrics.ts:25-28`) | Yes, always 7 numbers (`weekMetrics.ts:32-35`) |
| Population SD, stated in the tooltip | Yes (`weekMetrics.ts:42`, `:83`) | Yes (`weekMetrics.ts:41`, `WeekSummaryCard.tsx:14`) |
| SD 0 → "–" | `sd < 1e-9` (`weekMetrics.ts:43`) | `sd === 0` (`weekMetrics.ts:42`): fails for non-integer loads |
| Load change: DONE vs DONE, PLANNED vs PLANNED, "–" when previous is 0 | Yes; also "–" when this week's side has no load (`weekMetrics.ts:53-57`) | Yes, as the spec's formula (`weekMetrics.ts:52-54`); DONE blank for weeks not started (`:76-78`) |
| Tooltip: equation, Foster 1998, limits, ~2 reference | Yes; adds the session-RPE caveat (`weekMetrics.ts:83`) | Yes; adds "a reference, not a threshold" (`WeekSummaryCard.tsx:13-18`) |
| Load change tooltip: 10 % rule, Buist 2008 | Yes, with the trial's figures, 20.8 % vs 20.3 % (`weekMetrics.ts:87`) | Yes, in the spec's own words (`WeekSummaryCard.tsx:23-27`) |
| No colour warnings | Yes | Yes |
| Four required unit tests | All four (`weekMetrics.test.ts`) | All four (`weekMetrics.test.ts`) |
| Number format (not specified) | Monotony 2 decimals, "+12 %", "0 %" | Monotony 1 decimal, "+12%", "−13%" with U+2212, "+0%" |

Deviations:
- A: load change is "–" when this week's side has no load. By the spec's formula a rest week after a 300 TL week is −100 %; A shows "–". The glossary says "zero or missing" only for the previous week, so this case is decided quietly. It also hides −100 % on future weeks, which is useful, but it is not what was written.
- B: DONE metrics are blank until the week has started (`weekMetrics.ts:76`). This is an addition, tested and commented in code, but not in the glossary or the tooltip.
- B: an unplanned future week after a planned one shows PLANNED "−100%". That follows the spec's formula.
- A verified the Buist reference and wrote its numbers into the tooltip. The spec asked for the check ("verify the reference at build time"). B kept the spec's sentence.

## 4. Notable bugs or risks, ranked

### A
1. **Load change hidden for an empty week** (`weekMetrics.ts:25-28`, `:53-57`). A full rest week, or a week with activities but no load, shows "–" instead of −100 %. Semantic drift from the spec, medium impact.
2. **Silent dependency on `/api/methods`** (`PlanCalendar.tsx:71`, `:142-143`, `:170`). If it fails, every DONE load, sum and metric is "–" with no notice. Only the Activity list's error is shown.
3. **Week summary needs scrolling** (`WeekSummaryCard.tsx:65-72`, `:44`). Three lines per Sport plus three metric lines exceed 196 px with two Sports, so the metrics sit below the fold. Nothing is lost; it scrolls.
4. **Activity card barely differs from the background in the light theme** (`ActivityCard.tsx:26`).
5. **Title bar scrolls away** on a full day (`DayCard.tsx:34`).
6. Minor: `<p>` inside a `<button>` (`ActivityCard.tsx:20`, `:34`); no Structure bar at all when the Plan has no paced Step (`PlannedWorkoutCard.tsx:66`); "TL" label next to a "TRIMP" unit on the raw scale (`WeekSummaryCard.tsx:60`).

### B
1. **Exact `sd === 0` test** (`weekMetrics.ts:42`). Seven equal non-integer loads leave an SD near 1e-15, not 0. I checked: seven days of 61.6 give Monotony ≈ 8.7 × 10¹⁵, and 63 % of one-decimal values fail the same way. The card would show that number, and a huge Strain, instead of "–". Loads are floats, and a planned week of identical runs is plausible. The spec's "constant week → –" test passes only because it uses integers (`weekMetrics.test.ts:30-32`, `:67`). One-line fix.
2. **Week summary can clip** (`WeekSummaryCard.tsx:56`, `:64`). The Sport row is one no-wrap line of three pairs in a narrow column, and the card has `overflow: hidden`. Long times such as "1:10:00/57:30" plus distance and TL may be cut off with no way to scroll.
3. **Unit → scale table duplicates backend strings** (`dayActivities.ts:10`). A new or renamed unit gives "–" everywhere, silently.
4. **`colourOfStep` throws during render** for an unknown Step kind (`structureSegments.ts:30`). There is no boundary around the calendar, so a new kind from the API would blank the page.
5. **"+0%" for a small fall** (`WeekSummaryCard.tsx:34`), pinned by a test (`WeekSummaryCard.test.tsx:36-39`). Cosmetic, but the sign is wrong.
6. Minor: unlabelled TL and Time rows; hard-coded Running icon (`PlannedWorkoutCard.tsx:52`); `HelpMark` reads the whole tooltip as its `aria-label` (existing component, `activity/HelpMark.tsx`).

## 5. Maintainability, modularity and tests

**Structure**
- A extracts the day cell into `DayCard.tsx` (79 lines) and passes `onOpen` to the Activity card, so cards know nothing about routing. B keeps the cell inline in a 269-line `PlanCalendar.tsx` and calls `useNavigate` inside `ActivityCard.tsx:10`.
- B's `weekMetrics(week, activities, workouts, unit)` hides the previous-week lookup (`weekMetrics.ts:71-75`). A leaves it in the component: `dates.map((d) => addDays(d, -7))` (`PlanCalendar.tsx:202`).
- A moves `dayLabel` to `calendar.ts` and adds `todayLabel`, both unit-tested (`calendar.test.ts:78-88`). B leaves `dayLabel` private in the component, tested only through the page.

**Reuse**
- A reuses `trainingLoadValue` (`activities/columnValues.ts`), so the Planner shows the same load as the Activities table by construction. B writes `LOAD_SCALE_IDS` and `activityLoad` anew.
- B reuses the API's Steps for a simple run. A rebuilds them.
- Both reuse `SportIcon`, `formatPace`, `formatDuration`, `formatLoad`, `LAP_TYPE_COLOURS` and an existing help component (`Help` in A, `HelpMark` in B). A's `Help` is a real button with a short label; that is the better choice for screen readers.

**Naming and glossary**
- A's `StructureBarView.tsx` exports `StructureBar`, next to `structureBar.ts`: a file and export mismatch. B's `StructureBar.tsx` and `structureSegments.ts` are clearer.
- A repeats a capitalise helper twice (`PlannedWorkoutCard.tsx:12`, `weekSummary.ts:13`).
- A's tooltip texts live in the logic module (`weekMetrics.ts:81-88`), next to the formulas they describe. B's live in the component. Either works.
- B's glossary entries are the specs' text, placed beside related terms. A's are extended (population SD, DONE/PLANNED, the `loadChange` code name) and partly record its own "missing" rule. Both use the glossary terms in code and comments.
- B adds four `data-*` attributes to production markup as test hooks. A selects by role, text and structure.

**Tests**
- New tests in the planner folder: A 32, B 50 (my count of `it(` blocks, minus the 9 that existed).
- Formulas: both pin Monotony and Strain with a hand-checked week that separates population from sample SD. B writes the derivation in a comment (`weekMetrics.test.ts:21-22`); A states only the result (`weekMetrics.test.ts:23-24`). I recomputed both: 1.029 and 0.8165 are right.
- Wiring: A pins the previous-week wiring through the page with a hand value, "Load change –/+100 %" (141.8 vs 70.9). B pins Monotony 0.4 and Strain 17/24 through the page, with the arithmetic in a comment. B also checks the Plan-wide scale through the page (heights 1 and 200/345 on two cards). A checks the scale only in a unit test.
- Realism: B's fixtures are full API shapes and its navigation tests use the real router, by click and by keyboard. A mocks `useNavigate`, stubs `loadOf`, and uses `steps: []` for a simple run, which the API never sends.
- Edges: B covers week boundaries with a Sunday 23:30 −05:00 entry, both Load scales, unknown units, timed Steps, zero durations and number formats. A covers the load-problem case and a hanging Activity request. A has several weak assertions of the form `length > 0` (`PlannerPage.test.tsx`, "shows each card's load").
- Neither suite caught its own main flaw: B has no non-integer constant week; A has no test stating what a zero-load week after a loaded one should show.

## 6. What each did better

**A**
- Monotony is safe against floating-point error.
- Week summary rows are labelled and formatted as the spec's example ("TL 42 TL/–").
- Reuses the existing load lookup, so Planner and Activities table cannot disagree.
- `DayCard` extracted; routing kept out of the cards; labels unit-tested.
- Sport icon follows `workout.sport`.
- Buist reference verified and quantified in the tooltip, plus a caveat that Foster's ~2 was for session-RPE loads.
- Accessible help buttons and a real button for the Activity card.

**B**
- Stronger tests: more of them, derivations shown, page-level scale and metric checks, real-router and keyboard navigation.
- Activity card is really tinted; the failure notice matches the app's usual one.
- Day card keeps its title bar while the body scrolls.
- Load change follows the spec's formula; the one exception (weeks not started) is deliberate and tested.
- Uses the API's Steps for simple runs; `weekMetrics` owns the previous-week logic.
- Clearer file names and a glossary that matches the specs word for word.
- Minus sign typeset as U+2212; long Activity names truncated.
