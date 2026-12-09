---
name: leakage-safe-ml-validation
description: Leakage-safe validation for ML signals in trading — purged/walk-forward cross-validation instead of random K-fold, point-in-time features, label horizon discipline, baseline-first loops, and after-cost evaluation. Use when someone applies ML features/models to market data, proposes random train/test splits on time series, or reports suspiciously great ML backtest metrics.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Leakage-safe ML validation

## When to use / when not

- Use when: ML on time-series/market data — features, labels, CV scheme, or implausibly good ML results.
- Do not use for: classical non-ML backtests (use `honest-backtest`); pure significance (use `is-edge-real`); parameter walk-forward for rule-based strategies (use `walk-forward-validation`).

## Workflow

1. **Baseline first.** Beat the dumb rule (buy-and-hold, simple momentum/mean) before any model complexity. A model that can't beat its baseline out-of-sample is done.
2. **Point-in-time features only.** Every feature must be computable at decision time: fundamentals from publication date, no full-sample normalisation, no constituents known later. List each feature's availability lag explicitly.
3. **Label discipline.** Label horizon must not overlap the training window of adjacent samples (purge/embargo); overlapping labels across a split boundary is leakage by construction.
4. **Time-series CV.** Walk-forward or purged K-fold with embargo — never shuffled K-fold on time series. Report fold-by-fold OOS metrics, not one lucky split.
5. **Evaluate after costs, like a strategy.** Convert predictions to positions, charge costs on turnover, next-bar execution, hold-out untouched. Accuracy/AUC are diagnostics, not results.
6. **Suspicion check.** OOS Sharpe far above the literature/rule-based version (≈ >2 on daily data) ⇒ assume leakage and audit steps 2–4 before celebrating.

## Worked example

Audit excerpt: 'Random K-fold on overlapping 5-day labels leaks across folds. Switch: purged walk-forward, embargo = label horizon (5d). OOS accuracy 78% -> 54%; after costs, strategy Sharpe 0.2 — baseline wins.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Shuffled splits on time series; full-sample feature normalisation; reporting accuracy instead of after-cost P&L.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/leakage-safe-ml-validation` directly; check it is installed at `~/.claude/skills/leakage-safe-ml-validation/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/machine-learning.md` — signal-to-noise, bias–variance, leakage-safe validation table, the sane research loop.
- `references/glossary.md` — plain-English terms, when present.
