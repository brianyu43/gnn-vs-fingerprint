# GNNs vs. fingerprints on EGFR

On a scaffold split of 10,334 EGFR compounds from ChEMBL, **a random forest using ECFP fingerprints scored highest** among the four models below.

| Model | ROC-AUC | PR-AUC |
| --- | ---: | ---: |
| ECFP + Random Forest | **0.819 ± 0.001** | **0.770 ± 0.001** |
| ECFP + XGBoost | 0.814 ± 0.002 | 0.766 ± 0.007 |
| GCN-256 | 0.799 ± 0.010 | 0.718 ± 0.019 |
| AttentiveFP | 0.780 ± 0.003 | 0.694 ± 0.008 |

Scores show the mean and standard deviation across three seeds. The activity threshold was pIC50 ≥ 7.0.

**How novel was the test set?** No Murcko scaffold appeared in both training and test sets. Still, 47.2% of test molecules had a Tanimoto similarity of at least 0.7 to a training molecule. This comparison covers one target and one split strategy.

[Reproduce the benchmark](docs/benchmark.md#reproduce) · [Split analysis](docs/benchmark.md#scaffold-split-leakage-analysis) · [한국어 구현 가이드](docs/guide.md)
