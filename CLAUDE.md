# CLAUDE.md — context for Claude Code

## Owner
Tran Chi Anh (GitHub: chianh06102008), first-year Computer Science student at VinUni (CECS), UROP Volunteer.
Talk to me in Vietnamese. Everything in the repo is written in English.

## What this repo is
My work on the weekly UROP privacy exercises, one folder per exercise (`week-NN-<topic>`, numbered from 1;
week 1 = UROP Week 9). The first line of each week README gives the UROP week and dates.
Over time the exercise code becomes a pre-release privacy check tool for tabular data in `tool/`.

## Structure
- `week-NN-<topic>/` README (task, who wrote what, results, my conclusion, AI use), `notebook.ipynb`,
  `data/` (mentor's fictional CSVs), `results/`, `img/`
- `tool/` the tool (`privacy_audit/` package + `tests/`); plan in `tool/README.md`
- `notes/glossary.md` terms I have defined myself; `notes/papers/` paper notes, linked by DOI

## Rules for Claude
1. Never write my "My conclusion", "Before I start", "First pass", glossary definitions, paper notes,
   or a week's "AI use" section. You may ask questions, check my writing, point out errors, and fix grammar if I ask.
2. When you help write code, structure or explanations, say so, so I can mark it `[AI-assisted]`.
3. Do not add `Co-Authored-By: Claude` or any other Claude attribution to commits or PRs.
4. No paper PDFs and no real data. Only the mentor's fictional data or data I generate.
5. Ask before naming the mentor or teammates. In the repo, use roles ("mentor", "Teammate A").
6. For exercises and papers, ask guiding questions instead of giving answers, unless I ask you to check or fix.
7. Small commits after each work session. Never rewrite history to make the work look more regular.
8. Plain, true writing. No slogans.

## Status (2026-12-08)
Week 1 imported; conclusion, AI use and glossary written. Discussion answers and paper note still to write.
Week 2 (UROP Week 10) in progress. `tool/` not started (milestone 1: Week 9 functions as a module with tests).
