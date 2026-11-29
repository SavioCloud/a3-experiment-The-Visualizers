# Assignment 3 — Replicating a Classic Experiment: Execution Plan

**Team:** The Visualizers
**Repo (fork):** https://github.com/SavioCloud/a3-experiment-The-Visualizers
**Upstream (for the PR):** https://github.com/cs4804-26b/a3-experiment
**Target Pages URL:** https://saviocloud.github.io/a3-experiment-The-Visualizers/

---

## 0. What "full credit" actually means

The README mixes narrative requirements with a hard grading checklist. Here is the checklist we must be able to tick off, in order of grading weight:

| # | Requirement | Where it lives |
|---|---|---|
| 1 | Working experiment hosted on GitHub Pages | `index.html` + Settings → Pages |
| 2 | Data/stimulus generation implemented per Cleveland & McGill (1984) / Heer & Bostock (2010) | `js/stimuli.js` |
| 3 | **Three** chart conditions, each with a stated testable hypothesis | `js/charts.js`, README |
| 4 | Random trial order, random data each trial, two marked elements | `js/experiment.js` |
| 5 | Log2 error computed correctly (whole percentages, exact-match → 0) | `js/error.js` |
| 6 | **≥ 10 participants OR ≥ 200 trials per visualization**, 20+ trials per viz per participant | `data/master.csv` |
| 7 | Per-participant CSV saved; master CSV combining everyone | `data/` |
| 8 | Results figure: conditions ranked best → worst with bootstrapped 95% CIs | `img/results.png` |
| 9 | Screenshot/example image of **each actual visualization** as shown in the experiment | `img/cond-*.png` |
| 10 | README writeup: live link, description, screenshot, technical + design achievements, references | `README.md` |
| 11 | Fork → PR to upstream with the correct naming scheme | GitHub |

> ⚠️ Requirement 6 is the one teams fail. 10 participants × 20 trials × 3 conditions = **600 total trials**, which is exactly the 200/condition minimum. That leaves zero margin for a participant dropping out or a malformed CSV. **Plan for 12–15 participants.**

---

## 1. Key decisions to lock before writing code

These need agreement in the first meeting; changing them later invalidates collected data.

### 1.1 Condition choices (pick 3, keep one as the "baseline")

Recommended set — it is defensible, quick to build in D3, and directly comparable to the paper's figure:

| Condition | Hypothesis | Why interesting |
|---|---|---|
| **Bar chart** (vertical) | Lowest log2 error — position + length is the most accurate encoding | Baseline; must match C&M closely |
| **Pie chart** | Higher error than bar — angle/area is less precise than length | Classic C&M finding, easy to compare to published numbers |
| **Stacked bar chart** | Higher error than both — the marked segments do not share a common baseline | Best "extra credit" comparison vs. baseline |

Optional swaps if the team wants to be creative (the README explicitly encourages this): treemap, donut, radar, horizontal bar, upside-down bar, 3D bar. **Don't** test color vs. no-color and then also use color to mark the compared elements — that confounds the experiment.

> Decision to record in README: one sentence per condition explaining *why* we expected a difference. This is explicitly graded ("keep in mind a testable hypothesis for each").

### 1.2 Protocol (freeze this, then don't touch it)

- **Prompt:** "What percentage is the smaller of the larger?" (exact C&M wording).
- **Response:** number input, 0–100, whole numbers only, submit button / Enter.
- **Feedback:** none. Ever. No right/wrong indication between trials.
- **Trials per participant:** 24 per condition × 3 = **72 recorded trials**, plus 6 unrecorded practice trials.
- **Trial order:** all 72 shuffled once per participant (not per condition blocks).
- **Practice:** 2 per condition, generated with the same code, excluded from the CSV.
- **No time limit**, but record `trial_time_ms` (time from chart render to submit) as a sanity/quality check.
- **Instructions page:** explain task, show one labeled example (not from a condition), require a checkbox "I understand" before starting.
- **Optional but cheap:** anonymous participant ID auto-generated (`P01`, `P02`, …) and stored in `localStorage`, plus a "resume" if the tab is refreshed.

### 1.3 Marking style (this is an explicit grading point)

The README warns: **do not use color to mark the two compared elements.** Use the C&M convention:

- Draw a thin, dark horizontal line segment just above/inside each of the two marked bars, and label them **"1"** and **"2"** in small text.
- Same treatment for pie slices: thin radial/arc tick marks outside the two slices with "1"/"2" labels.
- For stacked bars: small tick lines + labels on the two segments.
- Charts are grayscale only (`#333`, `#999`, white). No drop shadows, no gradients, no rounded corners, no gridlines that imply extra encoding.

---

## 2. Programs and systems to use

| Tool | Purpose | Notes |
|---|---|---|
| **VS Code** | Editor | Live Server extension or `python3 -m http.server` for local testing |
| **Git + GitHub** | Version control, fork, PR | `origin` = our fork; upstream = `cs4804-26b/a3-experiment` |
| **GitHub Pages** | Hosting | Settings → Pages → Deploy from branch `main`, `/ (root)` |
| **D3 v7 (CDN, ESM)** | All chart rendering | Already imported in `index.html` as `https://cdn.jsdelivr.net/npm/d3@7/+esm` |
| **Chrome DevTools** | Responsive testing, screenshots, performance | Test at 1280×800 and 390×844 |
| **Python 3 + pandas + numpy + matplotlib** | Analysis and results figure | Alternative: R + tidyverse + ggplot2 (README explicitly suggests this) |
| **Google Sheets / Excel** | Backup spot-check of means and error formula | Use for a manual verification of 5 rows |
| **Screenshot tool** (macOS `Cmd+Shift+4`, or DevTools "Capture node screenshot") | Condition images for README | Must be the real rendered chart, not a mockup |
| **Zoom / Discord / in-person** | Running participants | 10–15 people, ~10 minutes each |

No backend, no build step, no `npm install`. Everything is static files so GitHub Pages "just works". Store data client-side and export CSV.

---

## 3. Repo structure to create

```
a3-experiment-The-Visualizers/
├── index.html              # single-page app shell + all screens
├── css/style.css           # layout, typography, chart container
├── js/
│   ├── main.js             # app state machine / screen routing
│   ├── stimuli.js          # Cleveland–McGill data generation
│   ├── charts.js           # bar / pie / stacked-bar renderers
│   ├── experiment.js       # trial sequencing, shuffling, timing
│   ├── error.js            # true percent + log2 error
│   └── export.js           # CSV build + download + localStorage
├── data/
│   ├── raw/                # one CSV per participant (P01.csv …)
│   └── master.csv          # concatenated, cleaned
├── analysis/
│   ├── analyze.py          # means, bootstrap CIs, figure
│   └── requirements.txt
├── img/
│   ├── cleveland-*.png     # existing reference images (keep)
│   ├── cond-bar.png        # screenshots of OUR experiment
│   ├── cond-pie.png
│   ├── cond-stacked.png
│   ├── experiment-ui.png   # full-page screenshot for README
│   └── results.png         # final ranked figure with CIs
└── README.md               # replaced with our writeup
```

> Keeping JS in separate files (rather than one giant inline `<script>`) makes the "technical achievements" section honest and the code reviewable. Load them as ES modules from `index.html`.

---

## 4. Implementation steps, in order

### Phase A — App skeleton (Day 1–2)

1. Replace `index.html` with an app shell containing four screens in one document, toggled by a `state` variable:
   - `#screen-welcome` — title, instructions, example marked chart, "Begin" button, participant ID field.
   - `#screen-trial` — chart `<svg>` container, prompt, `<input type="number" min="1" max="100">`, Submit button, progress indicator ("Trial 13 of 72").
   - `#screen-done` — thank-you, summary of count, textarea with CSV, "Download CSV" button, "Copy CSV".
   - `#screen-debug` — hidden unless `?debug=1`; shows the generated values, marked indices, and true percent (for our own QA; **must not** be reachable during real trials unless explicitly enabled).
2. `css/style.css`: centered 900px content column, system font stack, large readable chart (min 600×450 desktop, scales down), high-contrast text, visible focus state on the input, no distracting animation.
3. `js/main.js`: simple state machine `welcome → practice(6) → trials(72) → done`. Keep a single `experiment` object holding seed, config, trial list, and responses. Disable the Submit button until a valid number is entered; prevent double-submit.
4. Wire the existing D3 import; render a placeholder bar chart to prove the pipeline.

### Phase B — Stimulus generation (`js/stimuli.js`) (Day 2)

Implement exactly what the papers describe:

- Each trial uses **k ∈ {5, 6, 7, 8, 9, 10}** data points, random per trial (README allows 5–10; C&M used 5 or 10 — either is defensible, but be consistent and document the choice).
- Each value is a random integer **1–100** (avoid 0 — a true percentage of 0 is undefined). Uniform sampling, no repeats required.
- Choose **two distinct indices** to mark.
- **True percent** = `min(v1, v2) / max(v1, v2) * 100`, rounded to a whole number.
- Reject and regenerate a trial if:
  - the two marked values are equal (true percent 100% is a degenerate task),
  - true percent < 5% (log scale explodes and C&M's task range was ~5–95%),
  - true percent > 95%,
  - the two marked elements are adjacent in a way that makes them visually overlap in a stacked layout (optional polish).
- **Stratify coverage:** across each participant's 24 trials per condition, ensure true percentages span 5–95% in roughly equal bands (e.g. draw targets from {5–20, 20–40, 40–60, 60–80, 80–95}). This is what the README means by "cover the range of possible answers". Implement by pre-generating a target-band list, shuffling it, then sampling values that land in the band.
- Store the seed so any trial can be reproduced for the debug screen/screenshots.

```js
// sketch
export function generateTrial(rng, k, band) {
  for (let attempt = 0; attempt < 1000; attempt++) {
    const values = Array.from({ length: k }, () => 1 + Math.floor(rng() * 100));
    const [i, j] = pickTwoDistinctIndices(rng, k);
    const hi = Math.max(values[i], values[j]);
    const lo = Math.min(values[i], values[j]);
    const truePercent = Math.round((lo / hi) * 100);
    if (lo === hi) continue;
    if (truePercent < band[0] || truePercent > band[1]) continue;
    return { values, marked: [i, j], truePercent, k };
  }
  throw new Error("stimulus generation failed");
}
```

### Phase C — Three chart renderers (`js/charts.js`) (Day 2–3)

Each renderer takes `{values, marked}` and draws into a given `<svg>`. Common rules: grayscale, thin strokes, generous margins, fixed max scale of 100 so bar heights are comparable, no axis labels that give away values, no numbers printed on the chart.

1. **Bar chart** — vertical bars, equal width, small gap (~30% of bar width), baseline at y=0. Marked bars get a horizontal tick line above the bar top and a "1"/"2" label. Sort or shuffle bar order? **Keep generated order** (do not sort by height) so height must actually be read.
2. **Pie chart** — arcs proportional to values, radius fixed, no labels/legend, thin white stroke between slices. Mark the two slices with a small radial tick outside the arc plus "1"/"2". Do **not** explode the slices — that is a color-like cue that makes it too easy.
3. **Stacked bar chart** — single vertical (or horizontal) stack, segment heights proportional to values, total = sum of values. Two segments marked with ticks + labels. Note in the README that the marked segments have different baselines, which is the perceptual handicap being tested.

Acceptance test for each renderer: with `?debug=1`, overlay/print the true values and confirm the marked elements are the correct ones and proportions are exact. Screenshot each one at trial scale → save to `img/cond-*.png` immediately (requirement 9).

### Phase D — Trial engine and grading (`js/experiment.js`, `js/error.js`) (Day 3)

1. On "Begin": generate `72 + 6` trials (24 per condition per participant), shuffle the 72 recorded trials with a seeded RNG, and keep practice trials separate and first.
2. Render trial → start `performance.now()` → on submit, compute `trial_time_ms`, record the response, clear the input, advance.
3. **Error calculation** (`error.js`):

```js
// Cleveland & McGill (1984): log2(|judged − true| + 1/8)
// Whole percentages only. Exact match → 0 per assignment instructions
// (log2(1/8) = −3 would otherwise reward a lucky correct answer).
export function log2Error(truePercent, reportedPercent) {
  const t = Math.round(truePercent);
  const r = Math.round(reportedPercent);
  if (r === t) return 0;
  return Math.log2(Math.abs(r - t) + 1 / 8);
}
```

Also record raw `abs_error = |r − t|` for the README discussion, but **rank on `log2_error`** as required.

4. **Do not** show correctness after a trial. Show only "Response recorded" for ~300 ms.
5. Persist progress to `localStorage` after every trial (`key = a3:<participantId>`), so a refresh resumes instead of losing data.

### Phase E — CSV export and data pipeline (`js/export.js`) (Day 3–4)

1. Build CSV in-browser with a header row and one row per recorded trial. **Column schema (freeze this):**

```csv
participant_id,trial_index,condition,k,num_points,true_percent,reported_percent,abs_error,log2_error,trial_time_ms,values,marked_indices,timestamp
P01,1,bar,7,7,42,40,2,1.3219,4120,"12;88;42;57;31;66;79","0;2",2026-11-20T15:04:11Z
```

- `values` and `marked_indices` use `;` inside one quoted field so the CSV stays rectangular and re-generatable for verification.
- `condition` values: exactly `bar`, `pie`, `stacked` (lowercase, no spaces — makes groupby trivial).
- Timestamp ISO-8601 UTC. Participant ID from the welcome screen.
- No thousands separators, no units in numeric fields, UTF-8, `\n` line endings.

2. On the done screen: textarea with the full CSV + "Download `P01.csv`" (Blob + `URL.createObjectURL`) + "Copy to clipboard".
3. **Backup channel:** also POST the CSV nowhere (no backend) — instead require the participant to download it and, if running remotely, paste it into a shared doc/email. The facilitator must see the file before the participant closes the tab.
4. Per-participant files go in `data/raw/P01.csv` … `P15.csv`. **Do not edit these by hand** — if a file is malformed, re-run that participant or document the exclusion.
5. Concatenate into `data/master.csv` with a tiny script (one header, skip headers of the rest). Verify row count: `participants × 72`.

### Phase F — Local QA before any real participant (Day 4)

Run this checklist with 2–3 teammates as pilot participants; their data is disposable.

- [ ] 72 trials appear in a different order for two different pilot runs.
- [ ] Refreshing mid-trial resumes with the same remaining trials and no duplicate rows.
- [ ] Every condition appears exactly 24 times per run.
- [ ] True percentages cover 5–95 and the band distribution is sane.
- [ ] No chart shows color, values, axes, or tooltips that leak the answer.
- [ ] Both marked elements are unambiguously identified ("1" and "2" visible at 100% zoom and at 60% zoom).
- [ ] Pie slices sum to 360°; bar heights are proportional; stacked total is correct.
- [ ] Number input rejects empty, 0, >100, decimals, and non-numeric input.
- [ ] Exact-correct response yields `log2_error = 0` (verify in CSV).
- [ ] A known wrong answer (e.g. true 50, reported 25) yields `log2(25 + 0.125) ≈ 4.65`.
- [ ] CSV opens cleanly in Excel/Sheets with the expected number of columns and no shifted rows.
- [ ] Works in Chrome and Safari; layout holds at 390px width.
- [ ] No console errors.

Spot-check 5 rows by hand against `log2(|r−t|+1/8)` before trusting the pipeline.

### Phase G — Deploy and recruit (Day 4–5)

1. Commit and push to `main`; enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). Confirm the live URL loads over HTTPS and the D3 CDN import works there.
2. Put the live link at the top of the README **now**, so it is never forgotten.
3. Recruit **12–15 participants** (target; minimum 10). Suggested mix: classmates, friends, family, roommates. ~10 minutes each: 1 min instructions, 6 practice, ~8 min trials.
4. Script for the facilitator (read it verbatim so conditions stay comparable):
   > "You'll see a series of charts. Each one has two parts marked '1' and '2'. Tell me — or type — what percentage the smaller is of the larger. There's no feedback and no time limit. Please don't use a calculator or measure the screen; just estimate by eye."
5. Facilitator duties: confirm the participant ID, ensure the CSV downloads before they leave, rename to `data/raw/P##.csv`, log the participant in a tracking sheet (ID, date, device, notes).
6. Keep a **data log** (`data/participants.csv`: id, date, device, excluded?, reason). If someone is excluded, record why *before* looking at their results.

> Deadline pressure fallback: if we cannot get 10 people, the README allows "equivalent number of trials" — but that still requires ≥200 trials per condition, i.e. ~3 participants × 67 trials each. Do not rely on this; it also weakens the writeup.

### Phase H — Analysis and results figure (Day 6)

Use Python (or R if the team prefers — the README suggests R + ggplot2 with `stat_summary`).

1. `analysis/analyze.py`:
   - Load `data/master.csv`; coerce numeric columns; drop/exclude any flagged participants; print row counts per condition (must be ≥ 200 each).
   - Compute mean, median, SD, and N of `log2_error` per condition.
   - **Bootstrap 95% CI:** 10,000 resamples with replacement of the per-condition trials, percentile method (2.5th/97.5th). Seed the RNG for reproducibility.

```python
import numpy as np, pandas as pd

df = pd.read_csv("data/master.csv")
rng = np.random.default_rng(42)

def boot_ci(x, n=10_000):
    means = np.array([rng.choice(x, size=len(x), replace=True).mean() for _ in range(n)])
    return np.percentile(means, [2.5, 97.5])

rows = []
for cond, g in df.groupby("condition"):
    x = g["log2_error"].to_numpy()
    lo, hi = boot_ci(x)
    rows.append(dict(condition=cond, n=len(x), mean=x.mean(), ci_lo=lo, ci_hi=hi))
summary = pd.DataFrame(rows).sort_values("mean")
print(summary)
summary.to_csv("analysis/summary.csv", index=False)
```

2. Plot the ranked figure, **matching the style of `img/cleveland-results.png`** (lower = better, sorted ascending, horizontal point + CI bars, condition names instead of icons):
   - x-axis: "Mean log2 error" (label the direction so readers know lower is better).
   - y-axis: conditions sorted best → worst, with N in the tick label (e.g. "Bar (n=288)").
   - Error bars = bootstrapped 95% CI; annotate the mean value at each point.
   - Grayscale, no chartjunk, same fonts as the README body.
   - Save as `img/results.png` at 2× resolution.
3. Optional strong addition for the discussion: include C&M/Heer & Bostock reference values as a separate, visually distinct marker or a small comparison table (clearly labeled as published baselines, not our data).

### Phase I — README writeup (Day 6–7)

Replace `README.md` entirely. Required sections, in this order:

1. **Title + live link** (https://saviocloud.github.io/a3-experiment-The-Visualizers/) and a one-line description.
2. **The experiment** — what participants did, the prompt, trial counts, conditions, participant count, total trials. Embed `img/experiment-ui.png` (screenshot) immediately here.
3. **Conditions and hypotheses** — one paragraph + one real screenshot per condition (`img/cond-bar.png`, `img/cond-pie.png`, `img/cond-stacked.png`), each with the hypothesis stated *before* the results.
4. **Methods** — stimulus generation (k, range, true-percent definition, band stratification), randomization, marking convention, no-feedback protocol, error formula written out with the exact-match rule.
5. **Results** — `img/results.png`, the ranked table (condition, N, mean log2 error, 95% CI), and 3–5 sentences interpreting it (which condition won, whether it matches C&M, effect size, any surprises).
6. **Technical achievements** — be specific: D3 renderers from scratch, deterministic seeded stimulus generation, CSV export with a stable schema, `localStorage` resume, debug mode, no dependencies beyond D3.
7. **Design achievements** — be specific: grayscale C&M-style marking, no answer leakage, input validation, progress affordance, responsive layout, accessible contrast/focus states, low-friction facilitator export flow.
8. **Limitations / what we'd do differently** — sample is convenience, not crowdsourced; screen size/device differences; fatigue; no calibration of display; practice effect.
9. **References** — Cleveland & McGill 1984 DOI, Heer & Bostock 2010 DOI, D3 docs, the assignment video, any demo code referenced. The README explicitly requires this.
10. **Team / contributions** (helps the PR review and is good practice).

Sanity check on the writeup: a reader who never opens the code should be able to (a) understand the task, (b) see each visualization, (c) see the ranking, and (d) trust the numbers.

### Phase J — Submission (Day 7–8)

1. Final QA on the **live** Pages URL (not localhost): run one complete pilot with `?debug=1` and confirm the exported CSV is correct.
2. Confirm `data/master.csv` row count = participants × 72, and that ≥200 trials per condition.
3. Confirm every image referenced in the README exists at the exact path and renders on GitHub.
4. Commit, push, and open the PR **from our fork** to `cs4804-26b/a3-experiment`.
5. **PR title must follow the scheme:** `a3-FirstLastnameMember1-FirstLastnameMember2-...` (e.g. `a3-SavioKetnouvong-JaneDoe`). Do not use a generic title.
6. PR description: live link, one-paragraph summary, participant/trial counts, and a note that the README contains the full writeup.
7. Verify the fork still shows the repo as forked from upstream, and that Pages is serving `main`.

---

## 5. Suggested timeline

| Day | Work | Owner (fill in) |
|---|---|---|
| 1 | Lock decisions (conditions, protocol, schema); repo structure; app shell | |
| 2 | `stimuli.js` + bar renderer; debug screen | |
| 3 | Pie + stacked renderers; trial engine; error function | |
| 4 | CSV export + resume; pilot QA with 2–3 teammates; deploy Pages | |
| 5 | Recruit and run participants 1–8 | |
| 6 | Run participants 9–15; clean master CSV; analysis + bootstrap | |
| 7 | Results figure; README writeup; per-condition screenshots | |
| 8 | Live-site QA; PR with correct naming scheme; buffer | |

---

## 6. Risks and mitigations

| Risk | Mitigation |
|---|---|
| **Not enough data** (most common failure) | Recruit 15, keep a standby list, allow remote sessions over Zoom; the app is pure static so it runs anywhere |
| Participant closes tab before downloading CSV | CSV also available via "Copy" and persisted in `localStorage`; facilitator checks before they leave |
| Refresh mid-experiment loses data | Per-trial `localStorage` persistence + resume |
| Chart accidentally leaks the answer (color, labels, tooltip, axis ticks) | Grayscale-only renderers, no value labels, no axes, no tooltips; QA checklist item |
| Pie slices hard to read at small sizes | Fixed large radius, minimum 8px slice height in trials, test on mobile |
| True percentages clustered in a narrow range → weak results | Band stratification in `stimuli.js`; verify distribution before running participants |
| Excel mangles the CSV | UTF-8, no commas inside unquoted fields, ISO timestamps; open with "Data → From Text" for spot checks |
| Bootstrapped CI looks wrong | Seed the RNG, verify `n` per condition matches the CSV, never bootstrap the means of means |
| Pages 404 after deploy | Confirm branch `main`, root folder, and that `index.html` is at repo root; hard-refresh |
| PR to wrong repo/title | Upstream is `cs4804-26b/a3-experiment`; title scheme `a3-FirstLastname-...` |
| Someone edits raw CSVs by hand | Treat `data/raw/` as immutable; fix issues by re-running or documented exclusion |

---

## 7. Definition of done

- [ ] Live experiment URL works in a fresh incognito window.
- [ ] 3 conditions, each with a written hypothesis and a real screenshot in the README.
- [ ] Stimulus generation implemented from the papers and documented.
- [ ] Randomized trials, 5–10 points, 2 marked, no color cue, no feedback.
- [ ] Log2 error correct (whole percentages; exact match → 0); verified by hand on 5 rows.
- [ ] ≥ 10 participants **and** ≥ 200 trials per condition (target 12–15 / ~288 per condition).
- [ ] `data/master.csv` complete and consistent; per-participant CSVs retained.
- [ ] `img/results.png` ranks conditions best → worst with bootstrapped 95% CIs, C&M-style.
- [ ] README has link, description, screenshot, technical achievements, design achievements, references.
- [ ] Fork → PR to `cs4804-26b/a3-experiment` with title `a3-FirstLastname-...`.
- [ ] GitHub Pages enabled on `main`.
