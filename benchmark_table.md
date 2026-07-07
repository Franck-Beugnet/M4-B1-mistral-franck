# Tableau comparatif — Benchmark Mistral Assurances

> Document à remettre à **Inès Tabet** (responsable actuariat). Doit être
> lisible par un actuaire, pas par un data scientist.
> Auteur : `Franck` — Date : `2026-07-07`

## Méthodologie

- **Split** : `TimeSeriesSplit(n_splits=5)`
- **Métriques** : MAE, RMSE, R² (moyennes sur N folds)
- **Mêmes folds, mêmes features** pour tous les modèles (règle d'or *comparabilité*)
- **Hyperparamètres** :
	- `Ridge(alpha=1.0)` + `StandardScaler` dans un pipeline
	- `RandomForestRegressor(n_estimators=300, random_state=42)`
	- `HistGradientBoostingRegressor(max_iter=400, learning_rate=0.05, max_depth=8, random_state=42)`
- **Référence** : baseline `mistral-tarif-v1` (LinearRegression 2024)

## Tableau (à compléter)

| Modèle | MAE | RMSE | R² | Temps train (s) | Latence inférence (ms/1k) | Explicabilité (1-3) | Mémoire (Mo) |
|---|---|---|---|---|---|---|---|
| **mistral-tarif-v1** (baseline 2024) | 105.0 | 139.4 | 0.39 | ~0.1 | ~1.0 | 3 (très explicable) | ~0.5 |
| **ridge_scaled** | 117.9 | 156.9 | 0.228 | 0.007 | 1.17 | 3 (très explicable) | n.d. |
| **random_forest** | 52.9 | 79.5 | 0.779 | 2.513 | 120.29 | 2 (moyenne) | n.d. |
| **hist_gradient_boosting** | 51.8 | 75.9 | 0.798 | 4.318 | 35.57 | 2 (moyenne) | n.d. |

## Interprétation pour Inès

Le signal principal est clair: les deux modèles non linéaires divisent presque par 2 les erreurs par rapport à la baseline 2024 et améliorent fortement la qualité d'ajustement (R² ~0.78-0.80 contre 0.39). En particulier, HistGradientBoostingRegressor est le meilleur compromis précision globale (MAE/RMSE les plus faibles, R² le plus élevé).

En contrepartie, la latence d'inférence est plus élevée que Ridge. Pour un usage batch (recalibrage, simulation portefeuille), ce coût reste acceptable. Pour un scoring temps réel très contraint, il faudra fixer un SLA de latence et éventuellement préférer RandomForest ou un modèle simplifié selon la contrainte opérationnelle.

## Recommandation

Voir `verdict.md` (5 lignes max).

---

*Document remis à Inès Tabet — `<date>`.*
