# Carte de décision personnelle — M4-B1

> **Ton ébauche perso** de la grille de décision C4, **avant** la
> restitution collective de mercredi. À confronter aux propositions des
> autres pour construire la grille commune.
> Auteur : `Franck` — Date : `2026-07-07`

## Critères que je mobilise (mon ordre de priorité)

1. Performance prédictive en période de forte saisonnalité (R², MAE, RMSE)
2. Robustesse temporelle (validation avec TimeSeriesSplit)
3. Coût opérationnel (temps d'entraînement + latence inférence)
4. Explicabilité et acceptabilité métier/réglementaire

## Modèles que j'ai benchmarkés

> Liste rapide.

- Famille A : linéaire (Ridge + StandardScaler)
- Famille B : arbre (RandomForestRegressor)
- Famille C : boosting (HistGradientBoostingRegressor)

## Pour quel cas je choisirais chaque famille ?

> Si Inès me demandait *« et pour un cas X, vous prendriez quoi ? »*.

| Cas | Famille recommandée | Pourquoi |
|---|---|---|
| **Mistral Bike Sharing (saisonnalité forte)** | HistGradientBoosting | Meilleure précision globale (R² 0.798) et erreurs les plus faibles |
| **Cas similaire mais 100 lignes seulement** | Ridge | Moins de variance et risque de surapprentissage plus faible sur petit échantillon |
| **Cas avec exigence d'explicabilité réglementaire** | Ridge | Coefficients interprétables, justification plus simple devant métier/régulateur |
| **Cas avec latence < 5 ms imposée** | Ridge | Latence très basse (~1.17 ms/1k), compatible contrainte temps réel stricte |

## Analyse éthique et réglementaire (C2)

> ~5 lignes. Le geste : **évaluer s'il existe réellement des risques**, puis
> **conclure**. Conclure « risque faible » est une réponse valide et
> professionnelle — pas besoin d'inventer un problème.

- Le dataset contient-il des **données personnelles** ? Non, données agrégées de locations, pas d'identifiants individuels.
- Utilise-t-on un **attribut sensible** / y a-t-il un risque de **biais** envers une population ? Faible a priori (variables météo/calendrier), mais vigilance si extension future avec données socio-démographiques.
- Y a-t-il un enjeu **RGPD / confidentialité** ? Limité dans cette version, à réévaluer en cas d'ajout de données clients individuelles.
- Quel **impact sociétal** de l'usage du modèle (destinataires directs/indirects) ? Impact indirect sur allocation de flotte et qualité de service selon zones/horaires.
- **Conclusion** : risque C2 faible dans le périmètre actuel; maintenir un contrôle de gouvernance des données avant toute montée en production étendue.

## Ouverture — Robustesse d'une solution d'IA (hors C2, prépare M7)

> Cette activité **ne relève pas de C2**. C'est un **complément à ta décision
> C4** et une ouverture vers **M7** (menaces sur les systèmes d'IA) : un réflexe
> pro = évaluer les limites d'un modèle au-delà de ses performances. Une ligne
> suffit. Cf. mini-cours `06_Menaces_robustesse_essentiel.md`.

- **Vulnérabilité identifiée** : baisse de fiabilité possible en cas de dérive climat/usage (distribution différente de l'historique).
- **Garde-fou envisagé** en conception : suivi mensuel du drift + alerte + re-entraînement périodique; contrôle des bornes d'entrée en scoring.

## Ce que je veux apporter à la grille collective

> 1-2 contributions ou questions à pousser pendant la restitution.

- Proposer un critère de décision explicite "gain prédictif vs coût opérationnel" pour éviter un choix uniquement basé sur R².
- Introduire un seuil de bascule modèle (ex. latence maximale acceptable) défini avec métier avant industrialisation.

---

*Carte personnelle à compléter avant la restitution collective mercredi 11h30.*
