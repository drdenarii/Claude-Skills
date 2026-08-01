# Regression tool

A Claude Skill that lets students and instructors run OLS linear regressions
in Claude — importing data, cleaning it with Stata `.do` file commands,
computing results, running diagnostics, and building publication-style
tables — without Claude ever volunteering an interpretation of what the
numbers mean.

*Developed by Eric Dunaway, Wabash College (dunawaye@wabash.edu), in
collaboration with Claude (Anthropic), originally built with Claude Sonnet 5.*

## Why this exists

Most AI tools that "help" with a statistics assignment end up doing the
thinking for the student — compute a regression, then explain what it means
before anyone asked. This skill draws a hard line between the two: **Claude
computes, the student interprets.** Numbers, test statistics, and model
output are always presented as fact. What those numbers *mean* — direction,
magnitude, statistical or practical significance, a plain-English conclusion
— is never offered. If the student wants that, they ask for it directly, or
(in practice mode) Claude asks *them* a question about it and grades their
answer against a rubric.

The goal is a tool students can lean on for the mechanical parts of applied
econometrics without it quietly replacing the parts of the course they're
supposed to learn.

## What it does

- **Imports data** — `.csv`, `.xlsx`, and Stata `.dta` are the common cases,
  but it will attempt other formats too.
- **Translates Stata `.do` file commands** — a supported subset of data-prep,
  estimation, and post-estimation commands, mapped to their pandas/statsmodels
  equivalents.
- **Summary statistics** — on request, for variables the student names.
- **Runs OLS regressions** — with heteroskedasticity-robust (HC0–HC3),
  cluster-robust, or HAC/Newey-West standard errors on request.
- **Presents full results** — coefficients, SEs, t-stats, p-values, CIs, N,
  R², adjusted R², F-statistic, RMSE.
- **Hypothesis tests** — individual and joint/linear restriction tests.
- **Diagnostic tests** — heteroskedasticity (Breusch-Pagan / White) and
  autocorrelation (Durbin-Watson / Breusch-Godfrey); the student doesn't need
  to name the specific test, just the concern.
- **Visualizations** — residuals vs. fitted, residuals vs. a regressor,
  histogram/Q-Q plot of residuals, DV-vs-regressor scatterplots, scatterplot
  matrices, and a best effort at anything else asked for.
- **Publication-style export** — a formatted table (coefficient with
  significance stars, SE in parentheses, N and R²) with one-click copy
  buttons for both Word and LaTeX.

Every one of these beyond the core import-and-regress flow is **opt-in** —
none of it runs, and none of it is offered, unless the student asks for it.

## Two modes

On activation, the skill asks whether the session is for a **project**
(thesis, RA work, a paper — the analysis is the deliverable) or **practice**
(homework, exam prep, skill-building).

- **Project mode** presents results and stops there.
- **Practice mode** does the same, then asks 1–2 targeted interpretation
  questions drawn from a rubric-backed question bank and grades the answer —
  nudging toward what's missing rather than giving the answer away outright.

## Installation

This is a [Claude Skill](https://docs.claude.com) — drop the folder (or the
zip) into your Skills in Claude.ai, Claude Code, or wherever Skills are
supported, and it activates automatically when a conversation matches its
trigger conditions (importing data for regression, running a `.do` file,
asking for regression results, etc.).

## Repository structure

```
regression-tool/
├── SKILL.md                          # main skill definition and workflow
└── references/
    ├── stata-commands.md             # supported .do-file command → Python translations
    ├── question-bank.md              # practice-mode questions and grading rubrics
    └── publication-export.md         # Word/LaTeX export format and copy-button implementation
```

## Requirements

Runs in any Claude environment with Python code execution. Uses `pandas`,
`statsmodels`, and `matplotlib`; `pyreadstat` is used as a fallback for
`.dta` files that `pandas.read_stata` can't parse directly.

## Customizing for your course

This skill is meant to be portable, not tuned to one instructor's
preferences. If you're adapting it for your own course, the likely places to
adjust are:

- **Question depth** — how many interpretation questions get asked per
  output, and how strictly answers are graded (`references/question-bank.md`)
- **Supported commands** — the `.do` file command subset
  (`references/stata-commands.md`)
- **Scope** — this version covers OLS only; logit, probit, panel/fixed
  effects, and IV are explicitly out of scope for now

## Status

Actively developed and being tested against real course datasets before
wider release to other instructors.
