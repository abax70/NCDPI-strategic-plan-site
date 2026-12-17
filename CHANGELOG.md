# CHANGELOG — NCDPI Strategic Plan Site

Newest session first. Started 2026-07-15; earlier history lives in `git log`.

## 2026-12-17 — Geoff's 12/11 values: four 2026 actuals — DRAFT PR (not deployed)

- **2026 actuals entered by hand** (no `build-measures.py` regen — it still
  wipes `actual`): P1.M4 AP Performance **73.7%** (Record High holds: beats
  72.1 / 65.4, meets 67.0), P1.M2 ACT **18.4** (below the 18.8 target, up from
  18.3 → `approaching-target`; BiN shows no pill either way), P8.M2 Public
  School Enrollment **83.3%** (below 85.0 and down from 83.4 → status left
  null, the pillar builder's rule for a decline; BiN shows no pill), P1.M5 AP
  Course Participation **102,018** (meets 101,500 → `on-target`).
- Confirmed against sources: 73.7% and 102,018 in the Dec 2026 *Broaden
  Successful Participation in Advanced Courses* report
  (webservices.ncleg.gov/ViewDocSiteFile/121085, pp. 4, 10, 25); ACT 18.4 in
  ACT's *2026 Average Scores by State* PDF (NC, 94% tested). 83.3% is a DPI
  calculation, not checked.
- 102,018 is the report's **2026–27** current-year enrollment, so P1.M5's
  description says (2026–27). Its 2.6% growth implies 99,397 was 2025–26,
  not the (2024–25) the old label said.
- ACT source link → grad-class-database-2026 (also in
  `LandingPage_MeasureDetailsText.csv`, so a regen keeps it). `nextUpdate`
  rolled a year on all four. Stamp 2026-12-07 → 2026-12-17.
- `verify-2026-actuals.py` now covers all 8 actuals with per-measure valence
  (teal Meets / rust Below) and walks the BiN carousel. All five verify tools
  PASS.

## 2026-12-07 — AP badge swap + December refresh — DEPLOYED

- **AP badge → 2025-26 version** (Hallie's file,
  `images/Badges/25-26_Badges-AP.svg`) on both AP measures in
  `measures.json`: image, alt text now ends ", 2025-2026" (CGR precedent),
  press release → 2026-12-03 AP release (200 OK). Also updated the URL in
  `LandingPage_MeasureDetailsText.csv`, because `build-measures.py` refreshes
  `badgePressReleaseUrl` from that CSV (image/alt are PRESERVE fields). AP
  values untouched per Central Command: wait for Geoff. Old `Badges-AP.svg`
  kept, unreferenced.
- Found while doing it: the CSV still carries the **2025** CGR press release,
  so a BiN regen would revert CGR's live 2026 link. Not fixed (out of scope);
  in HANDOFF Traps.
- Walked dpi.nc.gov/blog pages 0–2 past 11/4: two new posts. **Added** the
  11/17 NC College Connect post as BlogNum 70 (statewide, no county), matched
  to P1.F4 (action P1.F4.A1 names NC College Connect) + P1.F5. 177 → 179.
  **Excluded** the 12/3 Catawba County Schools merger statement (governance
  statement, no decision yet; same rule as 10/1 and 10/21). Archive:
  `data/_Archive/blog_posts_2026-12-07_pre-update.csv`; draft:
  `data/blog_focus_area_matches_draft_2026-12-07.csv`.
- Smartsheet live pull: **zero status or launch-date churn since 11/9**;
  snapshot not committed. November rollover: past-due labels 5 → 9 (adds
  P2.F3.A1, P2.F3.A2, P6.F4.A3, P8.F3.A3 "Planned for November"); 3
  "Launches in December, 2026" (P5.F1.A2, P6.F4.A4, P8.F3.A4).
- Stamp 2026-11-09 → 2026-12-07. All five verify tools PASS (charts 8×3,
  bin-chips 14, chart-scales 36, value-labels 124 × 4 widths,
  2026-actuals). Local render of both AP carousel slides: new badge loads,
  zero console errors.
- Pushed `ac247a1..6c074a4` at 22:17 UTC (5:17 pm ET); live JSON showed
  2026-12-07 within ~35 s. Live spot-check: new badge + alt + link on both
  AP slides, College Connect story under P1.F4 and P1.F5 on `?p=1` Stories,
  footer "Dec 7, 2026", zero console errors.
- Andy: Geoff has gone quiet; his open questions are parked until Andy
  brings news.
- CALIBRATION: kickoff raised 1 confirmed flag (December refresh overdue —
  real: build reconciled 4 newly stale November labels); 2 decisions put to
  Andy (badge text/link, story matches).

## 2026-11-09 — story refresh + Smartsheet churn — DEPLOYED

- **The pre-board re-run queued for 11/2–11/3 never ran.** No data commit
  between 10/28 and today, so the site carried the "Oct 28" stamp and four
  stale "Launches in October" labels through the 11/4 board meeting.
- Walked dpi.nc.gov/blog pages 0–2 back past 10/21: one new post. **Added**
  the 11/4 Golden LEAF Schools Initiative post as BlogNum 69 (county Swain,
  the only school named), matched to P1.F2 (Golden LEAF is action
  P1.F2.A1). Andy struck the borderline P6.F1 draft. 176 → 177 matches.
  Archive: `data/_Archive/blog_posts_2026-11-09_pre-update.csv`; draft:
  `data/blog_focus_area_matches_draft_2026-11-09.csv` (approved row only).
- Smartsheet live pull: **10 actions Not Started → In Progress** since 10/28
  (P1.F2.A3, P2.F1.A3, P2.F2.A3, P6.F2.A1, P6.F2.A2, P6.F3.A3, P8.F1.A2,
  P8.F1.A3, P8.F3.A1, P8.F3.A2); no launch-date changes. Snapshot committed.
  Andy expected no update; the tracker had been touched (by whom/when not
  checked). Past-due labels 11 → 5 (P1.F4.A5, P2.F4.A2 Aug; P3.F1.A4,
  P5.F3.A4, P8.F2.A2 Oct). 4 "Launches in November" (P2.F3.A1, P2.F3.A2,
  P6.F4.A3, P8.F3.A3). Built as of today; Andy's standing call is that late
  items show late.
- Stamp 2026-10-28 → 2026-11-09. All five verify tools PASS (charts 8×3,
  bin-chips 14, chart-scales 36, value-labels 124 × 4 widths,
  2026-actuals).
- Pushed `d0e63a1..2df1fb0` at 21:20 UTC (4:20 pm ET); live JSON showed
  2026-11-09 within ~40 s. Live spot-check: Golden LEAF story under P1.F2
  on `?p=1` Stories tab, footer "Nov 9, 2026", zero console errors; live
  JSON spot-checked P8.F1.A2 In Progress, P3.F1.A4 past-due.
- CALIBRATION: kickoff raised 1 confirmed flag (missed pre-board run, real)
  and 1 resolved (two side branches already merged); 1 decision (story
  matches) put to Andy.

## 2026-10-28 — story refresh, Smartsheet unchanged — DEPLOYED

- Walked dpi.nc.gov/blog pages 0–2 back past the 10/1 boundary: two new
  posts. **Added** the 10/14 New Hope Elementary (Orange) ELD Recognition
  Award post as BlogNum 68, matched to P2.F4 + P1.F3 (174 → 176). Andy
  struck the drafted borderline P1.F4 (hurricane project). **Excluded** the
  10/21 joint statement on the proposed tax constitutional amendments
  (same call as the 10/1 CMS finance statement). Pre-update copy archived
  to `data/_Archive/blog_posts_2026-10-28_pre-update.csv`; draft kept as
  `data/blog_focus_area_matches_draft_2026-10-28.csv` (approved rows only).
- Smartsheet live pull: 110 statuses, **zero status or launch-date churn
  since 10/1** — confirms Andy's read that the tracker hasn't been updated;
  snapshot not committed. Labels unchanged: 11 past-due, 4 "Launches in
  October, 2026".
- Stamp 2026-10-12 → 2026-10-28. All five verify tools PASS (charts 8×3,
  bin-chips 14, chart-scales 36, value-labels 124 × 4 widths,
  2026-actuals).
- Pushed `e4595cf..9cec851` at 19:18 UTC (3:18 pm ET); live
  `pillar-data.json` showed 2026-10-28 within ~40 s. Live spot-check: story
  on `?p=2` and `?p=1` Stories tabs, footer "Oct 28, 2026", zero console
  errors.
- Built as of today, not `--as-of 11/1` (Andy chose this at kickoff): the 4 "Launches
  in October" labels go stale on 11/1, so a re-run is queued for Mon 11/2
  or Tue 11/3, ahead of the Wed 11/4 board meeting.
- CALIBRATION: kickoff raised 0 flags; 1 decision (month rollover) put to
  Andy.

## 2026-10-12/13 — story refresh + `/refresh-site` skill — DEPLOYED

**10/12 (committed, not pushed that day):**
- One new blog post: Northwest Elementary (Pitt) attendance bright spot,
  BlogNum 67. Two approved matches, P4.F2 and P6.F1 (172 → 174).
  Pre-update copy archived to
  `data/_Archive/blog_posts_2026-10-12_pre-update.csv`.
- Rebuilt `pillar-data.json` as of 10/12; stamp 2026-10-01 → 2026-10-12.
  The JSON diff is only the stamp + the two story entries, so no action
  status or launch-date churn reached the site.
- New project skill `.claude/skills/refresh-site/SKILL.md` (routine
  stories → Smartsheet → rebuild → stamp → verify → deploy); `.gitignore`
  now tracks `.claude/skills/`.
- No CHANGELOG/HANDOFF written on 10/12; the verify results from that day
  weren't recorded.

**10/13 deploy:**
- All five verify tools re-run on `2511aa7`: PASS (charts 8×3, bin-chips 14,
  chart-scales 36 charts, value-labels 124 charts × 4 widths, 2026-actuals).
  `update-stamp.py --check` OK.
- Pushed `541677d..2511aa7` at 14:23 UTC (10:23 am ET); the live
  `pillar-data.json` showed 2026-10-12 within ~40 s.
- Live spot-check passed: the story appears under P4.F2 (`?p=4`) and P6.F1
  (`?p=6`) on the Stories tab, footer "Oct 12, 2026", zero console errors.
- CALIBRATION: kickoff raised 2 unverified items: 10/12 verify results
  unrecorded (re-run, all PASS, so no consequence) and the 10/12 docs not
  written (real, fixed in `938c879`). Both were cheap to resolve.

## 2026-10-01 — SBE release: corrected 2025–26 values, YRBS, stories — DEPLOYED

Branch `sbe-2026-10-01` (prepared 9/29, plan + status board in
`notes/PLAN-SBE-2026-10-01.md`) fast-forwarded into master and pushed at
~10:17 am ET on Andy's go; Pages built `bc0b3f4` at 10:18 am ET.

**What shipped (9/29 prep work, first public today):**
- Corrected accountability values (brief: `notes/STRAT-PLAN-PORT-2026-10-01.md`):
  P1.M1 CGR 88.8 → **89.0**, P6.M1a low-performing schools 523 → **521**;
  P1.M10 59.2 and P6.M1b 10 unchanged. Record High chip, CGR badge, and
  On Target chips all still hold.
- YRBS P4.M6a–d live for the first time (short titles via DIM `MeasureLbl`).
- Two September blog posts + four approved matches (168 → 172).
- P2.F2.A2 licensure task force restored (110 actions).
- Launch dates from Smartsheet, not DIM_Actions; current-month grace →
  11 past-due labels, 4 "Launches in October, 2026".
- Pipeline: pillar builder preserves hand-set actuals and reads the sheet's
  "2026 (Actual)" column; `--as-of` flag.

**Release morning (10/1):**
- Final Smartsheet pull as of 10/1: 110 live statuses, zero status or
  launch-date change; PulledDate-only churn not committed.
- Stamp 2026-09-02 → 2026-10-01 (`bc0b3f4`); all five verify tools PASS.
- **Gate held correctly:** at 10:08 am ET the accountability dashboards were
  still pre-correction (CGR 88.8%, Regional statewide 523). Site waited until
  Andy reported them deployed, then re-check matched every figure: CGR,
  Landing, and LTG 89.0%; Proficiency 59%; Regional `landing.json`
  NC-SEA 682 → 521 schools, 23 → 10 districts.
- Live spot-check passed: values and chips, YRBS cards (titles,
  "Path to 8% by 2029", phone-width year labels 2025/2027/2029), P8.F3.A2
  "Launches in October, 2026", both new stories under their focus areas,
  "Last updated Oct 1, 2026", zero console errors.
- Missed the 9:00 am target by ~1 h 20 min, waiting on the dashboard
  deploy (deliberate: site must match the dashboards).
- Found at kickoff: `sbe-2026-10-01` had been published to GitHub on
  9/29 3:44 pm ET (plan said never push). Pages builds only from master, so
  the live site was unaffected; the branch was publicly readable for ~2 days.
- CALIBRATION: kickoff raised 1 flag (branch published early), confirmed
  real, no consequence (the hold window had passed).

## 2026-09-10 — colleague-facing "how we built this with Claude" write-up

A colleague asked how the dashboard was built with Claude — the flow, major
steps, how Claude produced the site, and what tools were used. Wrote
`notes/working-with-claude.md`: a non-technical explainer grounded in the repo
(PROJECT-PLAN.md, this CHANGELOG's history, the `data/build-*.py` pipeline, the
`tools/verify-*.py` suite, and the `.claude/skills/` routines) rather than a
generic account. Covers the Tableau→website pivot, the CSV/XLSX→JSON pipeline,
hand-authored HTML/CSS/JS pages, verification (verify scripts + Playwright +
axe/pa11y), and GitHub Pages deploy.

- Doc only, no site/data touched — no linter applies.
- Placed in `notes/` (not repo root) to keep a meta-doc out of the Pages root,
  consistent with the other internal working docs already there.
- No PII, nothing embargoed, no tokens.

## 2026-09-02 (later) — headline callouts catch up to the 2025–26 actuals

Andy's go ("update those dates, asap") closed the one decision left from the
port. On all four updated measures: `currentValue` + `currentDescription` now
show the 2026 actual with a (2025–26) tag; status chips updated per
`derive_status`'s own vocabulary — P1.M1 "Record High — 88.8%", P1.M10
"Approaching Target" → **"On Target — 59.2%"**, P6.M1a/b "Baseline Year" →
**"On Target — 523 / 10"**; `nextUpdate` advanced (P1.M1 next-cohort text →
September 2027; the other three "October 2026" → "September 2027"). One JS
fix rode along: the BiN record-year pill scanned only `baseline` entries and
still said "Record High · 2025" — it now also sees `actual` and shows
"Record High · 2026". Verified rendered (chips, callouts, pill, zero console
errors); verify-2026-actuals + bin-chips + charts pass; stamp unchanged
(2026-09-02). Deployed same day.

**Carry-forward sharpened:** a `build-pillar-measures.py` regen would revert
these chips too (`derive_status` reads baselines only) — the preservation fix
must cover status derivation, not just the `actual` field (HANDOFF item 4).

## 2026-09-02 — CGR badge swapped to the 2025–26 record-high version (same branch)

Graphics team delivered `images/Badges/25-26_Badges-GradRate.svg` ("Highest
4-Year Graduation Rate in NC History, **2025–2026**" — same shield design,
new year) to replace the 2024–25 badge everywhere. Both references updated
(the static `<img>` in best-in-nation.html and `badgeImageUrl` +
`badgeAltText` in measures.json; alt text now carries the year in both
places). Verified rendering live: badge draws, correct file, zero console
errors. Stamp 2026-09-01 → 2026-09-02. Old `Badges-GradRate.svg` kept on
disk, unreferenced (deletion is Andy's call).

**Deployed:** `badgePressReleaseUrl` swapped to the 9/2/2026 DPI release
("2026 Graduation Rate Reaches Historic High…", from Andy, verified 200),
then — on Andy's explicit go, embargo lifted — `bin-2026-actuals` merged to
master and pushed (push = deploy; spot-check the live site after the Pages
rebuild).

## 2026-09-01 (evening) — 2025-26 actuals populated on branch `bin-2026-actuals` (NOT live)

**Context:** Geoff reversed his own October hold by email (~5:30 pm): "populate
now." Andy hand-carried the port brief from Accountability-Team
(`notes/STRAT-PLAN-PORT-2026.md`) and asked for the charts updated **but not
made live** — today is 9/1 and the 2026 embargo lifts Wed 9/2, so everything
sits on the local branch, unpushed. Merge = publish.

### The port (`8da1273`)

- Four 2026 `actual` values set, first use of the field: P1.M1 CGR **88.8**
  (target 88.0), P1.M10 proficiency **59.2** (56.0), P6.M1a low-performing
  schools **523** (650), P6.M1b districts **10** (21). All four meet target →
  all four bars verified teal. Values verified 9/1 against the
  Accountability-Team pipeline; correction window open until the 10/7 SBE.
- The brief's baseline correction (P1.M1 2025: 87.7 → 87.8) was **already
  merged** (`cd736fe`, 8/14) — nothing to do.
- The brief's planned embargo pre-commit hook was **never built** — nothing to
  remove.

### Engine fix (`7a240ee`) — decrease trajectory tick anchor

P6.M1b's 2026 actual (10) undershoots even its 2030 target (13), so the
series minimum stopped being the final target and the decrease branch's
`tickStart = minV` broke the target-on-a-labeled-tick invariant — caught by
`verify-chart-scales.py` doing exactly its job. Lattice now anchors at the
final target and extends down by whole steps (no-op when nothing undershoots).
pillar.html only; the BiN copy hardcodes the increasing case (documented
divergence). The *increasing* branch has the mirror edge in both copies —
logged in HANDOFF, not fixed.

### New checker (`231f95b`) — `tools/verify-2026-actuals.py`

Valence (teal #077890 on all four 2026 bars), values, P6 flipped-axis
engagement, and card legends. Mutation-tested: a below-target actual fails
three ways (value, rust color, missing legend entry). All five tools pass on
the branch.

### Left for Andy (in HANDOFF)

Headline callouts (`currentValue`/`statusLabel`/`nextUpdate`) on the four
measures still say 2024–25 — wording is his call ("record high" is a claim).
Stamp date preference. Plus a new trap: `build-pillar-measures.py` regeneration
would wipe hand-set actuals — gate the next wave on preserving them.

## 2026-09-01 — Stories + Smartsheet refresh; the October-SBE measure hold is recorded

**Context:** `/kickoff` with Andy's agenda: update stories and Smartsheet actions.
Branch had diverged 1-and-1 (local devcontainer commit vs. remote CGR baseline
fix `cd736fe`, 87.7 → 87.8, flagged by leadership 8/13); merged cleanly (`9848789`).

### Smartsheet pull (`ced5d01`)

- Live pull, 110 statuses: **zero churn since the 8/3 snapshot.** P7.F3.A3 and
  P8.F2.A1 still Not Started, unchanged — the "deliberate or mis-click?" question
  keeps for Geoff.
- Only content change: six Not Started actions crossed their 2026-09-01 launch
  date (P5.F3.A4, P6.F2.A1, P6.F2.A2, P6.F3.A3, P8.F1.A2, P8.F1.A3), so their
  cards flip "Launches in September, 2026" → past-due "Planned for September,
  2026". 28 past-due labels total now (22 August + 6 September).

### Stories refresh (`508e140`, `91a1162`)

- Blog pagination walked past the 6/25 boundary — the two-month summer gap is
  real. **Two new posts** (62 → 64): the 8/26 Mo Green statement on the Meta
  social-media settlement and the 8/28 Back to School Message 2026-27.
  Pre-update `blog_posts.csv` archived to
  `data/_Archive/blog_posts_2026-09-01_pre-update.csv`.
- Five matches drafted (`data/blog_focus_area_matches_draft_2026-09.csv`);
  **Andy struck the borderline P4.F1** match for the Meta statement and approved
  the other four: Meta → P4.F2; Back to School → P1.F5, P1.F2 (10 Million Book
  Challenge), P3.F1. Final CSV 164 → 168 matches.
- The Meta statement was **matched, not left unmatched** like the SB 227/Leandro
  legal statements — its substance is well-being policy (it even cites the
  P4.M6a–d YRBS indicators). Andy concurred.
- Rebuilt; stamp 2026-08-04 → 2026-09-01; **all four verify tools pass.**

### Decisions

- **HARD GATE (Geoff, via Andy 9/1): the 9/2 accountability release does NOT
  update site measures.** CGR, proficiency, etc. wait for the **October SBE
  meeting (Wed 10/7)**, after the data correction window closes. Recorded in
  session memory (`project-strat-plan-measures-wait-october-sbe`).
- Andy meets Geoff **Friday 9/4** — launch-label wording, the P7/P8 status
  regressions, and `notes/geoff-open-questions.md` are the standing agenda.

### Found, not ours to fix

- Mo's 8/28 letter cites the graduation rate as **87.7%** — the site was
  corrected to **87.8** on 8/14 (`cd736fe`), so dpi.nc.gov's blog and this site
  now disagree. Comms-side fix; flagged for the Geoff meeting.

## 2026-08-04 — Review packet finished: Sections B and C, source lines get real links

**Context:** Opened as a `/kickoff`; the board views the site **tomorrow, 8/5**.
Andy resumed the review pass he'd said he would do "first thing." Sections B and C
are now complete, which closes the packet — Section A was done 8/3 and Section D's
questions are all answered. One genuinely new problem surfaced in C.

### Shipped — Section B's five source lines now carry real links (`94206f1`)

Andy added the two missing source URLs to the `StrategicPlan_measures` sheet and
replaced the Tableau embed URLs with `go.ncdpi.gov` permalinks, then re-exported.

**Those sheet edits do not reach the site on their own**, for two independent
reasons worth remembering: `sourceHtml` is a PRESERVE field, so the build reads it
and writes it back untouched; and the raw Source cells are still scratchpad prose
the pipeline deliberately refuses to publish (P2.M3a's carries meeting notes about
CSI/TSI schools, P4.M7's an analytic aside and the typo "Reprot"). So all five
lines were hand-authored in `data/pillar-measures.json`.

| Measure | Change |
|---|---|
| P1.M10 | → `go.ncdpi.gov/TestingState`. **Cosmetic** — the permalink redirects to exactly the `public.tableau.com` URL it replaced. |
| P2.M2a | → `go.ncdpi.gov/EPPEnrollment`. **Not cosmetic** — lands on the `EnrollmentCharts` view, not `EPPDashboardHome`. |
| P2.M2b | → same permalink as P2.M2a. Both measures share one link; Andy confirmed intentional. |
| P2.M3a | + link to the 2024-25 State of the Teaching Profession report. Labelled **"(PDF)"** — the URL is a direct 920 KB download. |
| P4.M7 | + link to the Annual Report on Discipline, Alternative Learning and Dropout 2024-25. Label stays "NCDPI Consolidated Data Report" per Andy. |

P5.M3 and P7.M2 keep no link — no public source document. P5.M3 also keeps
"public school units" rather than the sheet's newer "Reports from LEAs" (Andy's
call), which leaves the PSU-vs-LEA question open rather than silently resolving it.

- All five URLs return **200**, verified before publishing.
- All five confirmed to render as **real anchors** in `pillar.html` — no verify tool
  covers source lines, so this was checked directly against the served page.
- The rebuild refreshed P1.M10's sheet-derived `sourceLabel`/`sourceUrl` and changed
  **nothing else**. The re-cleaned workbook flipped no `Finalized?` flags (28 Y = 14
  pillar + 13 BiN + P5.M2 excluded), so no measure entered or left the site.
- Four verify tools pass. Stamp bumped 2026-08-03 → 2026-08-04.

### Section C — the three structural edits check out, but the P4.M6 names moved

All three 7/24 edits are in place, and none touches Best-in-Nation
(`BestInNationGoal` is unset on every affected row, so HANDOFF's rename warning
does not apply): `P2.M3c → P2.M3b` done and dormant; `P4.M6` split into a–d done;
`P6.M1c` removed — and `git log -S` confirms it was **never** in a built
`pillar-measures.json`, so nothing was ever published and no user sees a removal.

C2 needed no work: zero MeasureName-drift warnings and the DIM↔sheet reconciliation
reports "in sync," so all 12 name syncs held through the re-clean.

**The find: P4.M6a–d now have authored names in the sheet that are not names.**

| ID | DIM (Claude draft, 7/24) | Sheet (now) |
|---|---|---|
| P4.M6a | Missed School Due to Feeling Unsafe | Percentage of High School Students Who Felt Unsafe at School or On Their Way to School |
| P4.M6b | Student Sense of Belonging | Percentage of High School Students Who Feel Like They Belong at Their School |
| P4.M6c | Students Reporting Poor Mental Health | Percentage of High School Students Who Reported That Their Mental Health Was Not Good |
| P4.M6d | Students Feeling Sad or Hopeless | Percentage of High School Students Who Felt Sad or Hopeless |

**Andy's read: the DIM names are correct as *names*; the sheet's long forms are
really metric descriptions that landed in the wrong column.** Being sorted out, but
explicitly **not before 8/5**.

Two things make this worth carrying loudly. First, **no part of the pipeline can
see it** — the MeasureName drift check only fires on `Y`-flagged rows and these are
`*`; the "in sync" reconciliation compares IDs, not names. It surfaced only because
Section C sent someone looking. Second, under C2's own *sheet wins, DIM follows*
rule, the moment Shaun confirms and these flip to `Y` the sheet text becomes the
card titles — at 86 / 75 / 84 / 58 characters, against live titles that are far
shorter.

There is an unused lever: `menuLabel` falls back to `name` only when DIM's
`MeasureLbl` is empty (`build-pillar-measures.py:596`), and `MeasureLbl` is blank on
every pillar measure today. A short `MeasureLbl` plus the long official
`MeasureName` would satisfy both needs without renegotiating anyone's wording.

### Also found, not fixed (both pre-existing, both in `measures.json`)

Neither is in the packet's count — the packet said 4 hand-authored source lines,
HANDOFF corrected it to 8, and the true number is **10**. P1.M8 and P8.M2 live only
on the Best-in-Nation side and have never been through a review pass.

- **P8.M2's Statistical Profile link returns 403** to a scripted client even with a
  browser user-agent. Could be an APEX app refusing non-browsers, or a dead deep
  link — indistinguishable from the container. **Needs a human click.**
- **P1.M8's Perkins link has moved** — `cte.ed.gov/pcrn/explorer` now redirects to
  `octae.ed.gov/pcrn/explorer`. Works, so not urgent.
- **P2.M2a/b's `sourceLabel` is still mangled** from the sheet ("( calculated as
  number of candidates…", unbalanced paren, truncated mid-word). Invisible, because
  `sourceHtml` wins in rendering — but it will be inherited by whoever touches it.

## 2026-08-03 — Pre-board integrity pass: three false claims removed from the live site

**Context:** Geoff back in town; the board views the site **Wed 8/5**. Opened as a
`/kickoff`. Plan was a board-readiness QA pass plus Andy's description review. The
QA pass found more than expected, and consumed most of the session.

### Fixed — the site was making three false claims

**1. 22 action cards claimed "Launched" for actions that had not started.**
`ActionLaunchDate` is a *planned* date; `format_launch_text()` renders "Launched
<Month>" the moment it passes, knowing nothing about status, which is merged ~400
lines later. Worse than a visible contradiction: the pillar card shows `launchText`
**instead of** the status when `hasStarted` is false (`pillar.html:1719-1722`), so
the words "Not Started" appeared nowhere — a flat false claim. 13 of the 22 were a
single `2026-08-01` cohort that crossed the line three days before the board
meeting; the oldest had been live since January. Fixed with a reconciliation step
at the status merge (the first point where both facts are known) → **"Planned for
August, 2026"** (Andy's choice from four options). The landing-page "What's in
Motion" ticker was already immune — it requires `hasStarted AND launchDate <=
today` — so this brings the pillar cards up to the standard the ticker already set.

**2. Bar value labels were showing wrong numbers at 375px.** Each label paints an
opaque white pad before its text, so overlapping labels don't merely crowd — the
later one **erases the tail** of the earlier. `97,317` rendered as `97,31`,
`382,964` as `382,96`. Fixed with a collision cull in `valueLabelsPlugin`: first
and last labels always survive (baseline + 2030 target), interior labels drop when
they would touch a kept neighbour. Desktop has zero collisions, so it is a no-op
there. Landed in **both** `pillar.html` and `best-in-nation.html` per the parity rule.

**3. "Last updated Jul 15, 2026"** in every sidebar while the site served 7/27
data including two new Pillar 6 measures. See the `update-stamp.py` note below.

### Added — `tools/verify-value-labels.py` (the fourth verify tool)

The label bug was invisible to all three existing tools: `verify-charts.py` proves
only that a canvas painted non-blank pixels (a clipped label paints fine, and it
passed at 375px throughout), `verify-chart-scales.py` checks axes, `verify-bin-chips.py`
checks DOM. A canvas is opaque to the DOM, so both plugins now publish their culled
set as `chart.$drawnValueLabels = {drawn, total}` and the tool asserts four
invariants: no two **drawn** labels overlap; first and last always survive; a
non-empty draw set; non-empty label text.

- **PASS on 108 charts** across 375/768/1280/2560. `--self-test` fires all four
  invariants with no false positive, no browser needed.
- **Proven against the real bug, not just synthetics:** temporarily disabling the
  cull made it fail with **51 problems across 27 charts** at 375px, then pass again
  on restore.
- That test corrected the session's own scoping error — see Corrections below.

### Added — `tools/update-stamp.py`, and the stamp changes meaning

`lastUpdated` was stamped `TODAY` by `build-pillar-data.py` on every run, which was
wrong in both directions: a no-op rebuild bumped it, while the 7/24 and 7/27 measure
waves (which run `build-pillar-measures.py`) never touched it at all.

- **New definition (Andy):** the date the dashboard changed *for a user* — updated
  measure data, Smartsheet action data, or stories, **or** a structural change big
  enough for a user-facing changelog.
- Rule (a) is mechanical, so the tool fingerprints the built JSON the site serves
  and bumps only on a real content change. Rule (b) is a judgment call no
  fingerprint can make, so it is `--force`.
- `build-pillar-data.py` now **preserves** the field. `--check` exits 1 when content
  moved without a bump — wire it into a pre-push; it caught the 7/15 staleness on
  its first run. Baseline lives in the new tracked `data/stamp-state.json`.

### Data — Smartsheet live refresh (110 statuses)

First live pull since 7/15. **5 status changes**, and the refresh notably did *not*
resolve the "Launched" problem — which is what proved it was a content bug rather
than stale data (Andy's instinct: "I doubt those Aug actions started over the
weekend"). Two are **regressions** worth Geoff's eye:

- Forward: `P2.F1.A2`, `P5.F1.A5`, `P7.F2.A3` → In Progress.
- **Backward: `P7.F3.A3`, `P8.F2.A1` → Not Started.** P7.F3.A3 had flipped
  *forward* in the 7/15 refresh, so it has now moved twice.

### Content

- **`P6.M1b` definition corrected.** Andy supplied the statutory language from the
  DPI site. The draft's denominator ("schools that receive a performance grade") was
  wrong; G.S. 115C-105.39A(a) requires schools that received **both** a performance
  grade **and** a school growth score. **`P6.M1a` was verified accurate as drafted** —
  "does not exceed expected growth" is exactly equivalent to the statute's "met or
  not met expected growth" given the three growth designations.
- **Disaggregation note applied** to `P1.M1` (BiN) and `P1.M10` (Pillar 1) from
  Geoff's email. Both Source lines *already* linked the exact dashboard he wanted
  "click here" to point at, so a literal reading would have put the same URL on
  screen twice; Andy chose to fold it into the existing link instead. Written as
  `sourceHtml` — a PRESERVE field in both build scripts — so it survives the next
  data wave. A `sourceLabel` edit would have been silently overwritten.

### Review — partial, deliberately not closed out

Andy reviewed the P6 statutory question and nodded the other four descriptions,
then ran out of gas ("will review first thing tomorrow"). Sections B (`sourceHtml`)
and C (DIM structural edits) of the review packet are **not** signed off.
**`DRAFTED_SINCE_REVIEW` was left untouched and the TSV was not regenerated** —
removing IDs early has laundered unreviewed prose as approved twice already.

### Corrections to this session's own record

- **The label bug was reported as affecting 2 measures; it was ~27 charts / 51
  collisions at 375px.** The ad-hoc sweep used a fallback formatter measuring raw
  values (`97317`, `17.0`) instead of rendered strings (`97,317`, `17.0%`), plus a
  fallback font — both made labels look narrower than they are, so percentage
  measures came back clean when they were also colliding. The fix already covered
  them; only the description of the scope was wrong. The new tool reads what was
  actually drawn and does not have that blind spot.
- **The review packet's "4 hand-authored `sourceHtml`" count was already stale** —
  there were 6 (P2.M2a/b also have them). Today's edit makes 8.
- `pillar.html`'s deep-link param is **`?p=N`**, not `?pillar=N` — cost one wasted
  screenshot round (also recorded in the 7/15 entry).

### Notes

- **`notes/geoff-open-questions.md`** (new) — rolling short-form ask list, 15 items,
  8/3-new ones marked. `meeting-agenda-20260803.md` stays as the backing detail.
- No Geoff check-in was held 8/3.

## 2026-07-27 (session 3) — Andy's title edits land; Pillar 6 goes live; axis-invariant tool

**Context:** Third session of 7/27. Andy made his 5 sheet edits and pulled a fresh
export mid-session. This session consumed that export end-to-end. Geoff still out,
back **8/3**; board meeting **8/5**.

### Data wave from the 7/27 export: 12 → 14 measures

- **Pillar 6 charts for the first time** — `P6.M1a` Low-Performing Schools (baseline
  685, target 450 by 2030) and `P6.M1b` Low-Performing School Districts (23 → 13).
  Both are decrease measures with a single 2025 baseline, the same shape as P4.M7 /
  P5.M3 / P7.M2. Pillars 3 and 8 keep the placeholder.
- **`P8.M2` did NOT go live** — it is a Best-in-Nation row and is skipped by the
  pillar pipeline. An early read of the Y-flag census guessed otherwise; the
  pipeline run corrected it.
- **All 5 title edits landed**, plus the `Febuary 2027` → `February 2027` fix.
  A structural before/after comparison of the JSON confirmed **zero data movement**
  in the existing 12 measures — only names, slugs, menuLabels and the one date.
  Preserved hand-authored fields all survived.
- P2.M2b's "Traditional **Education** → **Educator**" fix missed the first export
  and was caught by verifying the sheet rather than trusting the edit list; Andy
  re-exported.

### DIM_Measures.csv name sync — 12 rows, warnings 20 → 8

- Sheet wins, DIM follows. Edited with line-level surgery rather than a CSV
  rewrite, because the file has ragged rows (a Google Sheets export artifact:
  some rows carry 28 trailing empty fields, others 6). Diff is exactly 12 in /
  12 out, no reformatting.
- **Verified the BiN page is untouched**: `data/build-measures.py` treats DIM
  `MeasureName` as *canonical* for Best-in-Nation measures, so this was checked
  before editing — all 12 renamed rows have an empty `BestInNationGoal` flag, and
  `data/measures.json` re-built byte-identical afterward.
- The 8 remaining warnings are all known no-ops: the four `sourceHtml` warnings and
  the P1.M10 bare-URL warning fire on the **raw sheet cell**, but hand-authored
  values are already in the JSON; two regression warnings are the status rule
  working as designed; P5.M2 is the by-name exclusion.

### Caught — the 7/27 labeling guard was itself incomplete

`DRAFTED_SINCE_REVIEW` in `tools/export-metric-text.py` listed only P1.M17b, so
**P2.M3a and P2.M4b** — drafted in the 7/24 wave, after Andy's 7/23 review — were
being stamped `Pillar - from approved description (Andy 7/23)` in the table headed
for Geoff. Same failure mode the map was added to prevent, one wave later. Map now
carries all five pending IDs and is commented with the add-on-draft /
remove-on-signoff rule. The table's 9 "approved" rows now match exactly the 9 Andy
reviewed on 7/23.

### Added — `tools/verify-chart-scales.py`

The 7/27 flat-at-zero bug was invisible to `verify-charts.py`, which only proves a
canvas painted non-blank pixels. This tool reads the **live Chart.js scale objects**
in a headless browser and asserts four axis invariants: every plotted value inside
`[scale.min, scale.max]`; no negative floor on a measure whose format cannot go
negative (the exact P1.M17b bug); the final target landing on a labeled tick (the
stated contract of the increase/decrease branches); and a non-degenerate axis.

- **PASS on all 28 charts.** `--self-test` runs the invariants against synthetic bad
  charts with no browser — all four fire, and a known-good chart produces no false
  positive.
- Charts are matched to measures via the enclosing `measure-<ID>` card, **not** by
  aria-label text: P2.M2a "…Program Enrollment" and P2.M2b "…Program Completion"
  share their first 30 characters, and a name-prefix match assigned both charts to
  P2.M2a and invented a violation. That false positive is why the ID lookup exists.

### Found while working

- **The export has a second worksheet, `Notes on Recommended Changes`, that the
  pipeline never reads.** It currently holds one row: P1.M5, with the "increase the
  **percentage number** of high school students…" text. The **main sheet's P1.M5
  goal cell is clean** ("increase the number of…"). So that phrasing is not a stray
  mid-edit typo of Geoff's awaiting his fix — it is a *recommended change* parked in
  a separate tab, consistent with the SPAC percentage idea. Worth watching as a
  change channel we would otherwise never see.
- **P1.M17b's `nextUpdate` typo is fixed at the source** — no longer a site-side
  concern.

### Drafted, pending Andy's review

- `P6.M1a` / `P6.M1b` `definition` + `currentDescription`, written in the
  established voice. **Both lean on the statutory definition of low-performing**
  (performance grade of D or F with growth not exceeding expected; a district when
  a majority of its graded schools are). That framing came from general knowledge,
  **not** from the repo or the sheet, and is flagged for Andy to confirm.
- `notes/review-packet-20260727.md` — one pass covering all 5 pending descriptions,
  the 4 hand-authored `sourceHtml` lines, and both sets of DIM changes. Contains **no
  raw sheet prose**, per the public-repo rule that also governs `measure-gaps.md`.

### Verified

- `verify-charts.py` PASS (8 pillars × 3 widths), `verify-bin-chips.py` PASS
  (14 chips), `verify-chart-scales.py` PASS (28 charts) + self-test PASS.
- Pipeline re-run after hand-editing the P6 descriptions was **byte-identical** —
  preserved fields survive.
- Pillar 6 screenshotted at 2560 and eyeballed: chips, descriptions, direction-aware
  "PATH TO … BY 2030" strips, baseline pills, source links all correct.
- `flake8 --max-line-length=100` clean on both changed tools; the only 3 findings
  are pre-existing in `build-pillar-measures.py`, which this session did not modify.

### Open

- **BiN disaggregation note is NOT an import.** Searching every cell of every sheet
  in the export found zero occurrences of "disaggregat". Per Andy, this was already
  settled in an earlier session today from a Geoff email: there are **no separate
  URLs** for disaggregated results, so the plan is hand-written text along the lines
  of "the data source displays results disaggregated by subgroup." The exact wording
  is not recorded here — it needs Andy's email. HANDOFF's prior wording ("these go
  into `data/measures.json` by hand **from the final export**") was stale and sent
  this session looking for data that was never going to be there.

## 2026-07-27 — P1.M17b included + flat-series axis fix; titles decided; metric-text table

**Context:** Second session of 7/27. The morning wrapup (12:42) closed the 7/24
work; an afternoon thread then built the metric-text export and ended before it
could be wrapped, leaving two untracked files. This session picked those up and
closed **both** decisions left open at the 7/24 wrapup. Geoff out all week, back
**8/3**; board meeting **8/5**.

### Decisions

- **P1.M17b is IN — the earlier recommendation to exclude it was wrong.** That
  recommendation read the all-zero series as missing data. Andy corrected it:
  the 0.0% baseline and the 0.0 targets are **real measured values** — NC is at
  zero EC-identification disproportionality and the goal is to hold there.
  Excluding it would have hidden true data. Flagged for Geoff on 8/3 instead.
- **Titles: clearer, not shorter.** Geoff invited shortening; Andy's answer was
  mostly the opposite — spell the acronyms out (EC → Exceptional Child, PIOs →
  Public Information Officer, LEAs → PSUs on P2.M4a). Five sheet cells change;
  three of the eight proposals were declined as already correct (P2.M2a, P1.M10)
  or better long (P2.M4b, kept parallel with P2.M4a). One genuine shortening:
  P4.M7, 57 → 40 chars, safe because the approved description still carries the
  concrete "five or fewer acts" threshold.
- **Bar-chart empty space on P1.M17b: left as-is** for Geoff to react to on 8/3.
  Collapsing the region for one measure would break card-to-card layout
  consistency.

### Fixed — flat-at-zero series rendered a NEGATIVE axis

Two bugs converged; the second was the real one and was not visible from the
symptom.

- **Direction misclassification.** `isDecreaseMeasure()` tests
  `finalTarget < firstObserved`. For P1.M17b that is `0.0 < 0.0` → **false**, so
  a measure whose goal reads "decrease disproportionality" took the *increasing*
  branch, anchored its target to the **top** of the plot, and padded below it.
- **Zero-gap fallback.** `Math.max(maxV - minV, 1)` invented a full percentage
  POINT of range for a flat series.
- Net effect: an axis of **-0.10% .. 0.025%** on a metric that cannot go below
  zero, with the flat line reading as "at the ceiling" when zero is its floor.
- **Fixes:** `derive_y_axis_max()` now returns `FLAT_ZERO_Y_MAX` (10.0) instead
  of `1.2 × 0 = 0` for a series with nothing positive
  (`data/build-pillar-measures.py`); a **flat-series branch** ahead of the
  increase/decrease split anchors the floor at 0 and takes the ceiling from
  `yAxisMax` (`pillar.html`); a **non-negative floor guard** shifts `tickStart`
  by whole steps so the target stays on a labeled tick. `isDecreaseMeasure()`
  deliberately left untouched so the other 11 measures cannot shift.
- **Parity rule honored:** the same guard landed in `best-in-nation.html`, where
  it is unreachable today (no BiN measure is flat or near zero) and commented as
  such. Fixing one engine would have left the landmine in the other.
- Result: axis `0% .. 10%`, ticks 0/2/4/6/8/10. Verified no-op for all 12
  charting measures.

### Added

- **P1.M17b `definition` + `currentDescription`** — the measure had **none**.
  Drafted 2026-07-27, **NOT yet Andy-reviewed** (the other nine went through the
  7/23 review). The description carries the "zero is the goal, and North
  Carolina is currently at zero" framing that makes a flat line legible.
- **`tools/export-metric-text.py` + `notes/measure-metric-text.tsv`** — from the
  unwrapped afternoon thread, now tracked. Builds a paste-ready 26-measure
  MeasureMetricTxt table for Geoff's sheet (BiN rows use existing metric text;
  pillar rows derive by stripping the year parenthetical off the approved
  description). P1.M17b was the only `NEEDS DRAFTING` row; now filled, zero gaps.
- **`notes/sheet-edits-20260727.md`** — turnkey list of Andy's 5 sheet edits, the
  3 no-ops, and the "Febuary 2027" typo (confirmed live on the rendered card).
- **`notes/meeting-agenda-20260803.md`** — the 8/3 Geoff agenda, consolidating
  the improvised defaults, the P1.M17b caveats, the P2.M4a unit question, and
  the MeasureMetricTxt proposal.

### Caught — a labeling bug that would have misled Geoff

`export-metric-text.py` stamped every pillar row
`Pillar - from approved description (Andy 7/23)`. Applied to the P1.M17b text
drafted minutes earlier, that would have laundered unreviewed Claude prose into
Geoff's sheet as Andy-approved. Added an explicit `DRAFTED_SINCE_REVIEW` map;
the row now reads `Pillar - DRAFTED 2026-07-27, pending Andy review`.

### Verified

- `verify-charts.py` PASS (8 pillars × 3 widths); `verify-bin-chips.py` PASS
  (14 chips, tints, console clean) — the latter also confirms the BiN JS edit
  parses and runs.
- Pipeline re-run is **idempotent**: the first re-run changed exactly one line
  (`yAxisMax`), confirming preserved fields survive and no 7/24 data moved.
- P1.M17b card screenshotted at 1280 and eyeballed before and after.
- `flake8 --max-line-length=100` adds **no new findings**; the three it reports
  are pre-existing and were deliberately left alone.

### Open

- P1.M17b's drafted description awaits Andy's review; its year suffix uses the
  site-standard `(2024–25)` but the source is SPP/APR **FFY 2024** — on the 8/3
  agenda.
- **P2.M4a LEA→PSU is a title change only.** It does not change what the sheet
  counts; if the underlying figure is a count of LEAs, the new title misstates
  it. Note the contrast: LEA is *genuinely correct* for P1.M17b, since Indicator
  9 is a federal IDEA determination made at LEA level. The site will
  legitimately use both words.

## 2026-07-24 — Geoff meeting + BiN chips shipped + data wave staged (wrapped 7/27)

**Context:** Lock day. Geoff emailed a morning update (titles in, BiN
sources updated, asterisked Finalized rows, a new BiN-chips request) and
met Andy at 3pm; the transcript came through partial, so outcomes were
reconstructed from Andy's debrief. Geoff is **out the week of 7/27**,
check-in **8/3**. The lock soft-landed: Y set locked-ish, asterisks
resolve when Shaun (YRBS) / Curtis (low-performing) confirm — Andy CC'd,
Andy flips them to Y.

### Shipped (commit `2b6e963`, pushed + Pages deploy verified live)

- **BiN measure-ID chips**: every Best in Nation measure now shows its
  measure ID above the title, mirroring the pillar cards' badge (Geoff's
  email ask). Chip text + pillar-bg tint update with the carousel; IDs
  come from measures.json's existing `measureId` (matches DIM). Verified
  all 14 as the carousel advances + 375/1280 screenshots; parity-rule
  departure commented in place (BiN-only markup).

### Staged this session, committed at this wrapup (drafts NOT yet Andy-reviewed)

- **Data wave from the 7/24 export: 9 → 12 measures** — new P1.M17b (EC
  disproportionality), P2.M3a (Beginning Teacher Retention), P2.M4b
  (Teachers in ATR). Pillar 2 hit 5 measures → **jump strip live for the
  first time** (verified, incl. no-pill rows). Existing 9 kept data +
  approved descriptions byte-for-byte; MeasureName column landed (sheet
  titles now win — 10 drift warnings pending the title decision below).
  Auto-split resolved sources for P4.M4 and P2.M4a.
- **Drafts for Andy's review**: P2.M3a + P2.M4b `definition`/
  `currentDescription`; hand-authored `sourceHtml` for P2.M3a, P4.M7,
  P5.M3, P7.M2 (prose-only source cells).
- **Pipeline fix**: `split_source` no longer leaves a dangling "(" in
  the label when the URL sat inside parens (hit P1.M17b, P2.M4b).
- **DIM reconciliation**: P2.M3c→P2.M3b rename (Geoff re-lettered),
  P4.M6 split into a–d with drafted names, P6.M1c removed (gone from
  sheet). Both directions reconcile clean.

### Decisions

- **From the meeting (via Andy):** Schools of Character OUT (Mo wants an
  action plan first — retires the literal-`NEW`-ID anomaly); P1.M5 stays
  a **count** through at least 8/5; Geoff adding "disaggregated results
  at source link" notes to some BiN Source cells (Superintendent request)
  → manual BiN import next session; improvised defaults to confirm 8/3:
  P4.M7 "five or fewer acts", P5.M3 "public school units".
- **Two Andy decisions deliberately left open** (top of HANDOFF):
  P1.M17b in/out (all-zero series renders a broken-looking empty chart;
  Claude recommends exclusion until data lands Feb 2027) and the
  title-shortening proposals (8 measures over ~40 chars).

### Verified

- verify-charts.py full PASS twice (post-wave, post-drafts); P1/P2
  screenshots eyeballed at 2560; BiN chip test script (scratchpad) all
  14 pass; preserved-field survival re-confirmed after hand-edits.

### Session mechanics

- 3pm-meeting transcript paste lost minutes ~4–22 (copy captured only
  the rendered scroll region); Granola connector turned out to have no
  account behind it. Reconstructed from Andy's debrief — next time
  scroll the full transcript before copying, or export it.

## 2026-07-23 — Description review complete; Geoff questions out; scratch cleanup

**Context:** Holding-pattern session two days before the **EOD Fri 7/24
measures lock**. No data wave yet (Geoff's fresh export lands 7/24). Main
event: Andy's pre-lock review of the 9 drafted measure descriptions (queued
from 7/22). Doc-only session — no code changes to commit.

### Descriptions reviewed — all 9 approved, zero edits

- Walked every measure's `definition` + `currentDescription` against its goal
  text. **All drafts stand as written; no JSON changes.** The 7/22 drafts move
  from "committed but unreviewed" to reviewed + approved.
- Adjudicated the four flags:
  - **P4.M7** — keep the concrete "five or fewer acts" (from the sheet's
    "0–5 acts" cell), not the goal's vague "none to a limited number."
    Contingent on Geoff: changes only if he wants it softened.
  - **P5.M3** — hold on the PSU-vs-LEA unit; description keeps "public school
    units" pending Geoff (source cell "16 PSUs (15 LEAs)"; charted value 15).
  - **P1.M5** — description correctly describes a *count* ("number of…"); the
    goal's "percentage number" is Geoff's known mid-edit typo (his fix).
  - **Year suffixes confirmed** — P1.M5 = full school year, P2.M2a/b = correct
    EPP reporting-year label, P7.M2 = school year. All "(2024–25)" stand.

### Geoff questions emailed (before the Fri 7/24 lock)

- Andy emailed Geoff: **P4.M7 wording** (keep "five or fewer" vs soften),
  **P5.M3 unit** (PSU vs LEA), plus the carried-over sheet anomalies —
  **P4.M6** shared by 4 YRBS rows, the literal **`NEW`** Measure ID, and the
  **missing P2.M3b**. Awaiting answers (not expected 7/23).

### Scratch cleanup

- Deleted 5 untracked scratch files, none tracked or site-referenced: the empty
  `images/HappyPeoplePhotos/StratPlan-Photos/` skeleton (only macOS `.DS_Store`
  cruft, no photos), `gradient-preview.html`, `pill-color-preview.html`,
  `checkdata_baseline.txt`, `checkdata_refreshed.txt`.
- **Flagged, not deleted:** `images/HappyPeoplePhotos/reporting-process-guide.html`
  — a 1,044-line EPP Performance Reporting Process Guide (dated 2026-05-07,
  references a non-existent `_Reference/` path). It's stray **EPP-Codebase**
  content misplaced in this repo back in early May; left in place for Andy to
  relocate to EPP-Codebase from the host (unreachable from this container).

## 2026-07-22 — Geoff's punch list: descriptions, footnote move, MeasureName prep

**Context:** Geoff + leadership's "last" feedback round (from the 7/22 3pm
meeting), four items, none contested. New anchor date agreed: **measures
lock EOD Fri 7/24** for the 8/5 board meeting. Andy ran out of gas before
reviewing the drafted description text — review carries to next session
(four specific flags in HANDOFF).

### Shipped

- **"Additional measures…" footnote moved to the top** of the Results
  panel (item 4) — now directly under the Actions/Stories/Results picker,
  above the jump strip and cards; BiN link stays at the bottom.
  `.results-footnote` margins retuned for the new position.
- **Description line on measure cards** (item 2): pillar.html now renders
  hand-authored `definition` as "**Description:** …" between the Goal and
  the status pill — same order and typographic treatment as BiN's measure
  header (CSS mirrored, incl. the ≤480px size step).
- **Drafted `definition` + `currentDescription` for all 9 live measures**
  into `data/pillar-measures.json` (both PRESERVED pipeline fields; a
  re-run after the edits was **byte-identical**, proving they survive
  waves). Voice matches BiN's LandingPage_MeasureDetailsText.csv style:
  plain language, jargon defined, big-number phrase + "(2024–25)"-style
  period suffix. P4.M7's draft uses the sheet's concrete threshold
  ("five or fewer acts", from the raw source cell) instead of the goal's
  vague "limited number".
- **MeasureName prep** (item 1, sheet column lands by 7/24): the pipeline
  now prefers the sheet's MeasureName when present and non-blank
  (tolerant header match — "MeasureName"/"Measure Name"/any case, since
  Geoff's actual spelling is unknown), falls back to DIM, and warns into
  the gaps report on sheet≠DIM drift. DIM keeps owning IDs, sort, and
  the BiN flag.
- Item 3 (sources) needed no code — Geoff updates the sheet's Source
  cells by 7/24; the existing auto-split/warn logic handles them.

### Verified

- `tools/verify-charts.py` full PASS (8 pillars × 3 widths).
- Screenshots eyeballed at 1280 and 375 (P1, P4): footnote position,
  Description line, big-number phrases all render correctly.
- Pipeline regression: re-run on the real 7/20 export → byte-identical
  JSON (MeasureName change is neutral while the column is absent).
- Synthetic-xlsx test of the MeasureName path: "Measure Name" header
  matched, sheet name wins + drift warning fires, identical name stays
  quiet. Confirmed the name-derived `id` slug is renderer-inert
  (pillar.html anchors key on `measureId`).

### Found while working

- **P5.M3 unit discrepancy**: Geoff's raw source cell says "16 PSUs
  (15 LEAs) have migrated" but the charted value is 15 — confirm with
  Geoff whether the measure counts PSUs or LEAs (affects the drafted
  phrase "public school units").

## 2026-07-21 — Graphics-team feedback round: three small visual fixes

**Context:** Graphics team reviewed the site and sent three requests (with
screenshots). All three shipped in one commit (`8d8aeab`, pushed + Pages
deploy verified live in ~75s). Andy meets Geoff 7/22 3pm for the "last"
feedback round before the 7/24 data wave.

### Shipped

- **Pillar 4 pink → Medium Orange (#C75128)**: the `--pillar4-text` token
  (was #CB5277) in index.html, pillar.html, best-in-nation.html, plus the
  `PILLAR_TEXT` JS map in pillar.html. Drives the active tab text and
  Stories links. **Contrast improved both places it renders**: 4.53:1 on
  white (the old pink was 4.19:1 — a latent AA miss for the 16px story
  links, despite the JS map's "4.5:1 on white" comment) and 4.22:1 vs
  3.90:1 on the panel bg for the large-text tabs. WCAG comment at the
  tab-btn rule updated with the new numbers.
- **Homepage photo-stack swap**: track girl (arms raised) to the top,
  painter to the bottom — her raised arms directly below the recycle-bin
  photo read as if she were holding the bin. HTML comment updated (the old
  one documented the opposite ordering rationale).
- **Mobile hero logo breathing room**: root cause — the 5px pillar-color
  bar (`.hero-banner::after`) overlaps the bottom of the logo strip once
  the hero stacks, and at ≤480px the 50px logo in a 60px strip had **0px**
  visible space above the bar. Fix: strip 80→88px (≤768px) / 60→72px
  (≤480px) + `padding-bottom: 5px` on the overlay so the flex-centered
  logo re-centers in the space *above* the bar (~12px / ~8.5px clear now,
  matching the pillar pages' logo band).

### Verified

- `tools/verify-charts.py` full suite PASS (first real use since it was
  promoted to a tool — 8 pillars × 3 widths, zero console errors).
- Headless screenshots of all three fixes at 375/700/1280; computed colors
  confirmed `rgb(199, 81, 40)` on the P4 active tab and story link.
- Production spot-checked after push: #C75128 serving on all three pages,
  new strip heights live, photo order flipped.
- Gotcha for future screenshot scripts: Playwright's `clip` uses
  *document* coordinates, not viewport — clipping y:0 after a scroll
  still shoots the top of the page.

## 2026-07-20 (second session) — Pre-7/24 prep: jump strip, DIM reconciliation, verify tool

**Context:** Prep session between the noon deadline and the 7/24 EOD data wave.
All three queued HANDOFF items landed, plus both open decisions resolved
(punch list now tracked; verify routine promoted to a tool).

### Shipped

- **Jump strip (punch #6)** in `pillar.html`: when a pillar has 4+ measures,
  `buildResultsTab()` prepends a nav card of anchor links — measure name left,
  status pill right — doubling as an at-a-glance status summary. Measure cards
  got `id="measure-<ID>"` anchors. **Deliberately NOT mirrored in
  best-in-nation.html** (parity-rule departure, commented in place: BiN's
  carousel renders one measure at a time, so anchors into stacked cards have
  no equivalent). No pillar triggers it yet (max is P2's 3), so it was
  verified synthetically: fetch-intercepted a 4th P2 measure → strip appears,
  all anchors resolve, all pill variants render (incl. no-pill for
  null-status P2.M2b), anchor click scrolls the card into view.
- **`tools/verify-charts.py`** — the twice-rebuilt scratchpad verify routine
  is now a real tool. Serves the repo on localhost, drives headless Chromium
  over 8 pillars × 3 widths (375/1280/2560): zero console/page errors, card
  counts vs pillar-measures.json (placeholder when 0), painted-pixel test on
  every canvas, and the jump-strip contract (present iff 4+ measures, one
  link per measure, no dead anchors). `--screenshots DIR` uses a
  taller-than-page viewport instead of `full_page` (the Chart.js mid-resize
  freeze gotcha from 7/20). Full run: PASS.
- **DIM two-way audit (punch #3)**: the sheet had restructured **five base
  measures into sub-splits** — P1.M17→a/b, P2.M2→a/b, P2.M3→a/c, P2.M4→a/b,
  P6.M1→a/b/c. Removed the 5 stale base rows from `DIM_Measures.csv`, added
  the 8 missing sub-ID rows (55 rows total, both directions now fully
  reconciled). Short names for the new rows are Claude drafts for Andy's
  diff review (e.g. "Beginning Teacher Retention", "Low-performing
  Districts"). Safe for the BiN build (DIM is lookup-only there; all 5
  removed bases were non-BiN). Pipeline re-run after the edits produced a
  **byte-identical pillar-measures.json** — neutral to the 9 live measures.
- **Gaps report now self-audits DIM (punch #3 follow-through)**:
  `build-pillar-measures.py` censuses ALL sheet Measure IDs (not just
  Y-flagged) and writes a "DIM ↔ sheet reconciliation" section into
  `data/measure-gaps.md` every run — unregistered sheet IDs, stale DIM IDs,
  malformed IDs, duplicate-ID rows. Registry drift can't silently recur.
- **`notes/punchlist-20260720.md` is now tracked** (Andy's call).

### Sheet anomalies found (for Geoff, via the gaps report)

- **P4.M6 is shared by 4 rows** (40–43, the YRBS mental-health items; one
  marked "Question removed from YRBS survey"). Needs distinct sub-letters:
  2+ flagged Y aborts the build; exactly one Y would chart under the
  ambiguous shared ID.
- Row 2 has a literal **`NEW`** as its Measure ID (Schools of Character).
- The sheet has **P2.M3a and P2.M3c but no P2.M3b** — possibly deliberate;
  confirm while pinging Geoff.

## 2026-07-20 — Deadline-day data wave + chunk E + punch-list build-out

**Context:** The noon deadline (Y-set populated; Geoff → Supt. Green today,
SPAC 7/21). Everything shipped and deploy-verified live well before noon.
**The pillar-measure-charts plan is now complete, chunks A–E.**

### Shipped (3 commits: `1e2b9a2`, `0c7bcb0`, `5fc264d`, all pushed + live)

- **Renormalize sweep** (`1e2b9a2`): one-time LF rewrite of 3 CRLF-stored
  CSVs (244 lines, content-identical under `--ignore-cr-at-eol`). The
  CRLF/LF churn issue is permanently closed.
- **Data wave** (`0c7bcb0`): fresh sheet export → **3 new P2 measures**
  (P2.M2a EPP Enrollment, P2.M2b EPP Completion, P2.M4a PSUs with Advanced
  Teaching Roles) — Pillar 2 went 0 → 3 charts with zero renderer changes
  (the conditional is data-driven, as designed). Added the DIM_Measures.csv
  registry rows for Geoff's finalized sub-IDs; fixed 3 DIM typos ("Rolese",
  "Stuff Pay", "$67 ,641"). The 6 existing measures came through
  byte-identical (no data changes this wave; preserved fields survived).
  Hand-authored `sourceHtml` for P2.M2a/b — Geoff's parenthetical
  methodology note had auto-split into the *link text*; now "NCDPI EPP
  Dashboard" links with the note trailing in parens. P2.M2b derives **no**
  status pill (2,096 → 2,088; the regression rule working as intended).
- **Chunk E accessibility** (`5fc264d`): audit came back strong — axe-core
  WCAG A/AA **zero violations** on Results tabs, status-pill text contrast
  8.9–13.7:1, every canvas already `role="img"` with plain-language labels,
  keyboard order sane. One real gap found and fixed: charts ignored OS
  **prefers-reduced-motion**; now `Chart.defaults.animation = false` under
  it, in BOTH pillar.html and best-in-nation.html (parity rule).
- **Punch list** (from Andy's review, `notes/punchlist-20260720.md`) —
  adjudicated all 6 items; approved recs built same-day in `5fc264d`:
  - **#1 Measure-ID chips** on measure cards (`.action-id-badge` reuse).
  - **#2 Gaps report**: pipeline now writes `data/measure-gaps.md` every
    run — per-measure missing sheet fields (for pinging Geoff) + the
    warning list. Tracked via a `.gitignore` negation of `data/*.md`.
    **Deliberately never quotes raw sheet cell text** (public repo; same
    rationale as gitignored `data/source/`). Day one: 9/9 measures have
    gaps (no WhyMeasureMatters anywhere; only P1.M5 has a Next update).
  - **#4a Nice-number y-max**: derived yAxisMax now rounds up to a nice
    mantissa (68.4 → 70, 3,720 → 4,000, 131,400 → 150,000) — matches the
    convention Andy's hand-set BiN maxes already followed (1.2× then round).

### Decisions

- **Stacked cards stay; no carousel** (punch #6). Decisive argument: the
  BiN carousel renders one measure's DOM at a time, so a print/PDF for a
  board packet would capture one chart of N; stacking prints the whole
  dossier, keeps Ctrl+F working, and keeps free heading navigation for
  screen readers. Independent design-agent opinion concurred. Mitigation
  for long pages: a **jump strip** (measure name + status pill as anchor
  links) when a pillar hits **4+ measures** — queued, no pillar triggers
  it yet.
- **Single source of truth** (punch #3): the JSON is *not* it. Three
  layers, each owning its slice — Geoff's sheet: data + what's finalized;
  DIM_Measures.csv: site-facing identity (official IDs incl. sub-splits,
  short titles, sort); pillar-measures.json: generated output + Andy's
  hand-authored presentation overlay. Claude edits DIM directly (Andy
  reviews via diff). Two-way DIM-vs-sheet audit queued.
- **Status vocabulary clarified** (punch #5): "baseline" was never
  blanket-replaced — it still applies to single-actual measures. The
  ladder: meets same-or-next upcoming target → On Target; improved vs
  prior year → Approaching Target; regressed → no pill. P1.M5 is
  Approaching because it improved but hasn't met the *2026* target
  (no 2025 target needed). BiN's statuses are hand-curated
  (record-high/baseline) and stay that way until a post-8/5 unification.
- **Screenshot-artifact gotcha** (worth remembering): a Playwright
  `full_page` capture of a page *taller than the viewport* expands the
  window mid-shot and freezes Chart.js mid-resize-animation — bars pile
  up at the left edge and look badly broken. Not a site bug. Use a
  viewport taller than the page when screenshotting chart pages.

### Session mechanics

- The chunk-C verify routine was rebuilt from scratch (prior session's
  scratchpad was gone): 8 pillars × 3 widths, per-canvas painted-pixel
  check, card counts vs JSON, console clean. Still scratchpad-only —
  candidate for `tools/verify-charts.py` if we keep rebuilding it.

## 2026-07-17 (evening) — Housekeeping before the Monday deadline

**Context:** Short end-of-day session to knock off quick, low-risk items ahead
of the 7/20 noon data wave. No feature work.

- **Deleted two stale untracked files** (both flagged in HANDOFF): the draft
  blog→focus-area match CSV (`data/blog_focus_area_matches_draft_2026-07.csv`)
  and the raw braindump note (`notes/pillar-measures-20260717.md`, content
  already graduated into the plan doc).
- **P1.M10 `sourceLabel` set** to "NCDPI Proficiency dashboard" in
  `data/pillar-measures.json`. Root cause found: the pillar.html render logic
  has no branch for a bare `sourceUrl`, so a measure with only a URL and no
  label renders **no Source line at all** — the label is what makes the
  Tableau link appear. (Still open: hand-authored `sourceHtml` for P4.M4,
  P4.M7, P5.M3, P7.M2.)
- **Added `.gitattributes`** (`* text=auto eol=lf`) to permanently fix the
  intermittent CRLF/LF churn between the Windows host and the Linux container.
  The one-time `git add --renormalize .` sweep of already-tracked files is
  deferred to the start of the next session (HANDOFF step 0) so its
  line-ending-only diff stays isolated from the data-wave work.

## 2026-07-17 (chunk C) — Pillar Results tabs render measure charts

**Context:** Third chunk of the pillar-measure-charts plan; same deadline chain
(Y-set populated by Mon 7/20 noon → 7/24 → 8/5 board meeting). Chunk D's
verification effectively rode along, since `data/pillar-measures.json` is
already real data.

### Shipped (pillar.html only, +918 lines)

- **BiN chart engine transplanted into pillar.html** — formatters, style-guide
  colors, hatch pattern, trajectory strip + annual bars, legend, notes/source
  block. Kept near-verbatim against best-in-nation.html on purpose (fix a bug
  in one → fix it in both; shared-file extraction is a planned post-8/5
  cleanup). Chart.js pinned at 4.4.7 + annotation 3.1.0, same as BiN.
- **Four deliberate departures from the BiN engine**, each commented in place:
  1. Measures stack vertically in `.measure-block` cards (no carousel);
     element lookups are per-block instead of fixed IDs; titles are h3.
  2. `$#,###` value format added to all three formatters (BiN has no dollar
     measures; the pipeline can emit one any wave).
  3. **Direction awareness** — for decrease measures (P4.M4 chronic
     absenteeism, 25% → 15%) the trajectory anchors the target as the *bottom*
     labeled tick (BiN hardcodes upward) and the meets/below bar coloring
     inverts via `isDecreaseMeasure()`.
  4. **New status band** — green pill for `on-target`/`record-high`, blue for
     `approaching-target`, muted gray for `baseline`/unknown; hand-authored
     `statusOverride {type, label}` always wins over derived fields; null
     status renders no pill (the pipeline's regression rule).
- **Lazy chart rendering** — tab panels are `display:none` when inactive, so
  a canvas rendered there sizes to 0×0. `buildResultsTab()` builds DOM
  immediately but defers Chart.js creation until the Results tab is visible;
  `switchTab()` flushes the pending render. Chart instances are tracked and
  destroyed on pillar switch.
- **Per-pillar conditionals** — P1/P4/P5/P7 get stacked measure cards + a
  "more measures coming" footnote + BiN link; P2/P3/P6/P8 keep the original
  placeholder (which already carries the BiN link). Decision 1 (no BiN
  duplication) holds.
- `pillar-measures.json` is fetched alongside pillar-data.json at init;
  a fetch failure degrades to the placeholder and never blocks
  Actions/Stories.

### Verified

- Headless Playwright at 375/1280/2560 across all 8 pillars: every canvas
  confirmed to **paint non-blank pixels** (not just page-load), placeholder
  states correct, pillar-switching while on the Results tab rebuilds cleanly,
  zero console/page errors. P1 + P4 screenshots eyeballed.
- Synthetic tests for paths real data doesn't exercise yet: `$#,###`
  formatting, `statusOverride` precedence (with star icon for record-high),
  null-status → no pill.

## 2026-07-17 (chunk B) — Pillar-measures pipeline built and verified

**Context:** First implementation chunk of the pillar-measure-charts plan
(deadline chain: Y-set populated by Mon 7/20 noon → more data by 7/24 → holding
pattern to the 8/5 board meeting).

### Shipped (commits `73f84d9` code + docs commit, both pushed)

- **`data/build-pillar-measures.py`** — repeatable cleaning script: reads the
  downloaded xlsx export of Geoff's `StrategicPlan_measures` sheet
  (`data/source/`, gitignored) and emits **`data/pillar-measures.json`** in the
  measures.json schema, so pillar.html can reuse the BiN chart component.
  Each data wave = re-run + work the warning list, not a re-clean.
- All plan decision rules implemented and tested (synthetic xlsx tests for the
  guards the real data doesn't exercise): strict-Y filter, duplicate-ID hard
  abort (no output clobber), widened `P#.M#[a-z]` sub-ID pattern with
  DIM_Measures.csv as registry (unknown / mid-split IDs excluded with loud
  warnings), P5.M2 excluded by name, format-aware parsing (percent cells are
  *fractions* with `%` number formats → converted to percent points; `-`/`.`/
  `TBD` → null), direction-aware derived status, BiN-style yAxisMax (1.2 ×
  series max, percent-capped at 100), end-of-run warning summary.
- **First real run: 6 measures charted** (P1.M5, P1.M10, P4.M4, P4.M7, P5.M3,
  P7.M2), 13 BiN rows skipped, P5.M2 excluded — matches the plan inventory.
  Output is contract-identical to a BiN measures.json entry (verified
  field-by-field) plus one new field, `statusOverride`.
- Testing caught and fixed a real bug: the sub-ID sibling check used
  `startswith`, which would have false-matched P1.M10 as a sub-ID of P1.M1.

### Decisions

- **New derived-status vocabulary** (chunk C renders it): `on-target` /
  `approaching-target` / `baseline`, labels like "Approaching Target — 24.3%".
  Derived fields regenerate every run; the hand-override lives in
  `statusOverride` `{type, label}` (preserved, renderer should prefer it). A
  regression vs. prior year derives *no* status (null + warning) rather than
  printing "Approaching target" over a decline.
- **Scratchpad prose never auto-publishes.** Most Source cells are Geoff's
  meeting notes (one literally contains an open question). Only clean
  "prose + one URL" or bare-URL cells auto-split; everything else stays null
  with a hand-review warning — fix-up channel is hand-authored `sourceHtml`
  (preserved field, BiN renderer already prefers it).
- **`data/source/` is gitignored** — the export carries staff-name columns
  (Chief / Business Owner / Responsible Person) and Geoff's raw notes; repo is
  public via Pages. The script never reads the staff columns (plan decision 6).
  Each machine downloads its own export; the generated JSON is tracked.

### Andy's warning-list to-dos (from the first run)

- Hand-author `sourceHtml` for P4.M4, P4.M7, P5.M3, P7.M2; add a human
  `sourceLabel` for P1.M10 (bare Tableau URL).
- P5.M2 chartability + P1.M5 mid-edit goal text ("percentage number of…") →
  raise with Geoff.

## 2026-07-17 (planning session) — Chunked pillar-measure-charts plan approved

- Sheet triage + column mapping session (chunk A of the work). Output:
  **`notes/plan-pillar-measures-20260717.md`** (commit `9675a19`) — the pickup
  doc for all implementation chunks: source/column mapping to the measures.json
  contract, sub-ID handling rules, today's Y inventory (20 Y rows − 13 BiN =
  7 net-new, P5.M2 excluded), and the chunk table (B pipeline / C rendering /
  D populate+verify / E accessibility) with per-chunk model recommendations.

## 2026-07-16 (pm) — Geoff meeting debrief folded into the plan

**Context:** Debrief of today's Geoff meeting (state board 2026-08-05). Worked as a
session from Central Command; the plan lands here per the new "notes local, dates up"
convention (Central Command keeps only the anchor dates).

### Plan
- **Primary remaining deliverable for the board update: the pillar measure charts** —
  identical in form to the best-in-nation (BiN) charts already built, but showing the
  measures tied to the non-BiN pillars. Geoff expects ~15 to have data by 8/5.
- **Source & pipeline:** measure data lives in a rough Google Sheet, `StratPlanMeasures`
  (Geoff's live scratchpad), not chart-ready. Finalized rows flagged `Y` in the
  **Finalized** column. Design call: build a *repeatable cleaning script* (not a
  one-time hand-clean) that reads the sheet and emits the BiN charts' data contract,
  since data arrives in waves.
- **Backward chain:** populate `Y` measures by Mon 7/20 noon (Geoff → Supt. Mo Green
  that day, SPAC 7/21); additional data by Fri 7/24 EOD; holding pattern
  (leadership-required changes + actions/stories only) to 8/5.
- **Open size-the-effort questions** parked in HANDOFF: were the BiN charts
  templated/scripted or bespoke? How many rows are `Y` right now?

### Docs
- `HANDOFF.md` rewritten around the pillar-chart plan (Where things stand / Next
  session / Open threads).

## 2026-07-16 — Hero polish before the Geoff meeting

**Context:** Meeting with Geoff today (state board 2026-08-05). Andy reviewed
yesterday's site edits and came in with a small punchlist. Kickoff synced the
laptop with the desktop's 5 unpushed commits (line-ending-only churn discarded
via `git restore .`, then fast-forward pull).

### Hero updates

- **Landing (`index.html`):** swapped the taglined `StratPlan-Dashboard-HomeHdr`
  lockup out; now uses `Logo-AchEdExc-WhiteOrange.png` — same clean AEE mark
  without the "Best in the Nation — Our 2030 Plan..." tagline, per graphics
  team's tagline-free preference. Also anchored the hero title ("Best in the
  Nation") to the same 1440px content frame as the sidebar heading, so on wide
  monitors it aligns with `STRATEGIC PILLARS` below instead of hugging the
  viewport edge (`max(40px, calc((100vw - 1440px) / 2 + 20px))` — mirror of the
  AEE-logo margin-right anchor on the right panel).
- **Best-in-Nation (`best-in-nation.html`):** biggest change of the session. Was
  a split hero (navy squares on left, WHITE panel with decorative corner squares
  on right, navy taglined logo). Now matches the landing treatment — one
  continuous blue-squares field spanning the full hero width with the
  `WhiteOrange` AEE lockup floating over the right side. Required hoisting the
  `.hero-banner-bg` <img> out of `.hero-banner-left` to be a direct child of
  `.hero-banner`, dropping `.hero-banner-left`'s solid navy background so the
  pattern shows through, and giving `.hero-banner` the navy fill + `overflow:
  hidden` treatment.
- **Pillar (`pillar.html`):** narrowed the CSS navy baseline strip from 5px to
  4px (~25%) — Andy's read was that it still felt thick. Logo asset unchanged
  (already tagline-free / squares-free).

### Docs

- Refreshed the "diverged forever — DO NOT reconcile" warning in the project
  `CLAUDE.md`: the divergence resolved itself once the desktop pushed its
  history and this laptop fast-forwarded; replaced the warning with a note
  about the recurring CRLF/LF line-ending churn between Windows host and
  container (verify with `git diff --ignore-cr-at-eol` before assuming files
  really changed). `CLAUDE.md` remains untracked in the repo by convention.

### Session mechanics

- Anthropic's Bash safety classifier was down intermittently through the
  session — auto mode kept blocking on any shell call. Workarounds: dropped
  out of auto mode for manual approvals, then switched to Opus 4.7 which
  cleared it. Preview server also needed `run_in_background: true` to stay
  alive between shell invocations (a plain `nohup` inside a wrapped Bash call
  gets reaped when the wrapper exits).

## 2026-07-15 (second session) — Smartsheet connector: tracker xlsx dependency replaced

**Context:** HANDOFF's queued task; meeting with Geoff 2026-07-16.

### Smartsheet-sourced action statuses (commit `2fe9658`, pushed + deploy verified)

- Discovered the tracker via the claude.ai Smartsheet connector: "Strategic
  Plan Actions Tracker" (sheet ID `6831169615122308`, NCDPI Strategic Plan
  Workspace), 110 rows with clean `Action ID` + `Status` picklist columns —
  a direct replacement for the manually downloaded xlsx.
- `build-pillar-data.py` status source is now a chain: **Smartsheet REST API
  (live, stdlib urllib, no new deps) → committed `data/action-statuses.csv`
  snapshot → legacy xlsx → hard abort.** A successful live pull rewrites the
  snapshot, so the committed copy self-refreshes.
- **The silent date-based fallback is deleted** — the trap that flipped 16
  statuses on 2026-07-15 when the xlsx was absent. The build now refuses to
  run rather than guess (tested: aborts with exit 1 before writing output).
- Token plumbing: `SMARTSHEET_API_TOKEN` env var or gitignored
  `data/.smartsheet-token` (one-line file; gitignore rule verified — repo is
  public via Pages, token must never be committed). Andy created the token
  file; the live-API path was tested with a real pull.
- **Data refresh shipped:** 5 actions flipped Not Started → In Progress per
  the live tracker (P5.F1.A3, P5.F1.A4, P7.F1.A4, P7.F3.A3, P8.F1.A1) —
  edits project leads made in Smartsheet since the last xlsx download.
  Verified rendering headlessly (pillars 5 and 8, no console errors; note
  pillar.html's query param is `?p=N`, not `?pillar=N`) and confirmed the
  GitHub Pages deploy serves the new statuses.

### Decisions

- Smartsheet's picklist value "Complete" is normalized to the site's
  historical display text "Completed" (`STATUS_DISPLAY` map in the script).
- **P2.F2.A4 exists in Smartsheet but not `DIM_Actions.csv`** — deliberately
  excluded pending Andy's investigation; the merge ignores unknown IDs, so it
  sits harmlessly in the snapshot.
- Two refresh routes now exist: ask Claude to "refresh statuses from
  Smartsheet" in any session (connector), or run the build on a machine with
  the token (live API). The scheduled download reminder Andy floated is moot.

## 2026-07-15 — Graphics-team hero updates + stories refresh (pre-Geoff-meeting session)

**Context:** Meeting with Geoff 2026-07-16; state board meeting 2026-08-05.

### Graphics team assets & suggestions (from 2026-06-10 meeting; Hallie's delivery)

- **Landing hero (`index.html`):** blue-boxes pattern now spans the full banner
  width (was clipped to the left panel — read as cut off on wide monitors).
  Replaced the white right panel with the new transparent-background white AEE
  lockup (`StratPlan-Dashboard-HomeHdr-HiRes.png`) floating over the pattern at
  85% opacity, still anchored to the 1440px content frame on wide viewports.
- **Pillar hero (`pillar.html`):** adopted the recreated gradient SVGs (graphics
  team removed the baked-in 10px navy bottom bar); the navy baseline is now a
  CSS `.pillar-hero::after` — full hero width (it previously stopped at the
  right panel) and thinner (5px, matching the landing strip weight). Right panel
  swapped to the new `StratPlan-Dashboard-PillarHdr-HiRes.png` lockup as a
  full-panel white block — this retired the per-pillar recolored patterns
  (`PILLAR_HERO_BG` removed from the JS).
- **Assets:** new logos → `images/Achieving Academic Excellence Logos/Dashboard
  Header Logos/`; new gradients replaced the old in `images/Background
  Patterns/_pillars/` (old SVGs archived to
  `images/_Archive/2026-07-15_pillar-gradients-with-navy-bar/`). Re-delivered
  `Header_Blue` PNGs were byte-identical to existing — no change.
- **Verified** headlessly (Playwright) at 375/1280/2560px on index + pillars 1,
  2, 4, 7 — no console errors.

### Stories refresh (32 new posts, 2026-01-29 → 2026-06-25)

- Scraped dpi.nc.gov/blog; appended 32 new posts to `data/blog_posts.csv`
  (now 62), counties extracted from post text.
- Matched posts to focus areas via four parallel matcher agents using the
  established conventions (1–4 substantive matches per post, one-line
  rationale). Result: 70 proposed matches across 30 posts;
  the Leandro and SB 227 legal statements intentionally unmatched.
- Andy reviewed and approved the draft as-is → folded into
  `blog_focus_area_matches_final.csv` (94 → 164 matches), reran
  `data/build-pillar-data.py`, verified Stories tabs render locally.
- Pre-update `blog_posts.csv` archived to
  `data/_Archive/blog_posts_2026-07-15_pre-update.csv`.

### Shipped

- Commit `a4fba10` pushed to master; GitHub Pages deploy verified **live**
  (production serves `lastUpdated: 2026-07-15`, 164 story matches; live-site
  hero screenshot checked at 2560px).
- `drupal-delivery/` removal (Andy deleted; committed at wrapup).

### Decisions

- `drupal-delivery/` declared stale (the Drupal-embed route is dead) — left
  untouched this session; Andy to delete. Hero changes were NOT mirrored there.
- `next-session-prompt.md` is gone (never committed); HANDOFF.md is the sole
  pick-up doc going forward.
- Landing logo opacity 0.85 and pillar baseline 5px are Claude's eyeball calls,
  flagged for Andy/graphics-team veto.
- **Rebuild trap found:** `build-pillar-data.py` needs
  `data/Strategic Plan Actions Tracker.xlsx`, which is absent in the
  devcontainer — the date-based fallback silently flipped 16 action statuses
  (including regressing a Completed action). Caught by diffing against the
  committed JSON; the previous build's statuses were restored before shipping.
  Any future rebuild here has the same trap until the tracker lives in-container
  or the Smartsheet connector replaces it.
