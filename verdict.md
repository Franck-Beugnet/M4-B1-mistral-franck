# Verdict — Recommandation Mistral Assurances

> **5 lignes maximum.** Document remis à Inès Tabet.
> Auteur : `Franck` — Date : `2026-07-07`

**Recommandation** : retenir `HistGradientBoostingRegressor` pour la prochaine version tarifaire (usage batch).

**Raison principale (chiffrée)** : meilleur compromis précision globale sur CV temporelle (R² = 0.798, MAE = 51.8, RMSE = 75.9), nettement au-dessus de la baseline 2024 (R² = 0.39).

**Condition de changement d'avis** : si la contrainte devient latence très faible (< 5 ms/1k) ou explicabilité stricte, je proposerais un modèle plus simple (Ridge) ou une alternative compromis validée métier.

---

*Verdict produit par <prénom>, <date>, dans le cadre du brief M4-B1 ATOS.*
