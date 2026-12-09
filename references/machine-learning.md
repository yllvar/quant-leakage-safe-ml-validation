
# 🤖 Machine learning for traders (without fooling yourself)

ML is powerful and dangerous in finance: markets are noisy, data is limited, and the future doesn't look like the past. The skill isn't fancy models, it's **validation**.

---

## The core problem: signal-to-noise

In image recognition the signal is strong. In returns, the predictable part is tiny (an R² of 1% can be valuable). Flexible models will happily memorise noise.

## Bias–variance trade-off

- **High bias:** too simple, misses real structure (underfit).
- **High variance:** too flexible, fits noise (overfit).
- Finance usually punishes variance more, so prefer simple, regularised models.

📘 [Lesson 08 · Least squares vs kNN](https://hft.md/learn/least-squares-vs-knn/) · [Lesson 09 · Bias–variance](https://hft.md/learn/bias-variance/)

## Regularisation

Ridge (L2) shrinks coefficients toward zero; Lasso (L1) sets many exactly to zero (feature selection). Both trade a little bias for a lot less variance.

📘 [Lesson 11 · Ridge & Lasso](https://hft.md/learn/regularization/) · [Ridge](https://hft.md/formulas/regression/ridge/) · [Lasso](https://hft.md/formulas/regression/lasso/)

## PCA

Finds the few directions that explain most of the variation in many correlated series (e.g. the “market”, “sector” and “rates” factors behind hundreds of stocks). Used in statistical arbitrage, yield-curve modelling and risk models.

📘 [Lesson 12 · PCA (3D)](https://hft.md/learn/pca/)

## Validation done right

| ❌ Wrong | ✅ Right |
|---|---|
| Random K-fold cross-validation on time series | **Walk-forward** or **purged, embargoed** CV |
| Features computed with future data (full-sample z-scores) | Expanding/rolling windows only |
| Tuning on the test set, then reporting it | Separate train / validation / untouched test |
| Labels overlapping across train and test | Purge overlapping samples + embargo |
| Reporting accuracy | Report **after-cost** P&L, Sharpe, turnover |

Tools: the ML4T skills package leakage-safe ML and validation as Claude skills; the /walkforward command automates walk-forward tests.

## A sane ML research loop

1. Start with a **baseline** that has no ML (e.g. a simple momentum rule).
2. Add features one family at a time; each must have an economic story.
3. Use a regularised linear model first. Try trees/boosting only if linear clearly works.
4. Walk-forward, after costs, vs the baseline. If ML doesn't beat the baseline out of sample, keep the baseline.

## Further reading

- López de Prado, *Advances in Financial Machine Learning* (Wiley, 2018)
- Jansen, *Machine Learning for Algorithmic Trading* (Packt, 2nd ed. 2020)
- More in books

---

**Next:** 🎢 Options maths →
