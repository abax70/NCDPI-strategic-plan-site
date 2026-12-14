---
purpose: Standing rules for Claude sessions in NCDPI-strategic-plan-site. Live status lives in HANDOFF.md, not here.
updated: 2026-12-14
---

# CLAUDE.md — NCDPI Strategic Plan Site

The public dashboard for NCDPI's strategic plan: pillar pages (`index.html`,
`pillar.html`), the Best in Nation page (`best-in-nation.html`), measures and
action statuses built from the plan's Smartsheet, and matched blog "stories."
Served by GitHub Pages from `master`.

## How work runs here
- **Monthly refresh:** the `/refresh-site` skill (`.claude/skills/refresh-site/`)
  is the recipe. Build as of the run date and let late items show late; never
  backdate or wait on a sheet owner (Andy's standing call).
- The other project skills cover the pieces: `rebuild-data`, `refresh-blogs`,
  `check-data`, `check-images`, `review-dashboard`, `dashboard-accessibility`.
- Read HANDOFF.md's "Traps (live)" before regenerating any `data/*.json`.

## Rules
- **This repo is public.** Never commit check files (`checkdata_*.txt`),
  scratch CSVs, or `data/.smartsheet-token`. Check `git status` before every
  commit.
- **Pushing to `master` deploys the live site**, so a push needs Andy's yes
  (or `/wrapup`). Local commits at each checkpoint need no approval.
- Line endings are normalized by `.gitattributes`; if a file shows as changed
  but `git diff --ignore-cr-at-eol` is empty, it is noise: don't commit it.
- Charts follow NCDPI conventions via `chart-chooser` / `chart-creator`; pin CDN
  library versions and verify charts render before calling a build done.
