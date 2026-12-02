# Verdict — Modèle de scoring Pyrenex Crédit v2

> Document destiné à Sophie Léger (Lead Data, Pyrenex Crédit).
> 1 page max.

## Contexte

Le modèle de 2017 ratait 95 % des défauts, et un nouveau dataset est disponible : l'objectif était de décider s'il faut remplacer ce modèle par une v2 réentraînée.

## Démarche

J'ai utilisé 24 000 prêts, découpés en train/test interne (split stratifié 80/20, random_state=42). J'ai comparé un Dummy et 2 RandomForest sur le F1 macro et le ROC-AUC, puis évalué une seule fois le modèle retenu sur un holdout de 6 000 prêts jamais vus.

## Verdict chiffré — capacité de tri

| Métrique | baseline 2017 (test 2017, chiffres de son README) | v2 (holdout) | Variation |
|---|---|---|---|
| F1 macro | 0.5018 | 0.6106 | +0.1088 |
| ROC-AUC | 0.7296 | 0.7346 | +0.0050 |
| Rappel défaut | 0.05 | 0.6491 | +0.60 |
| Précision défaut | 0.61 | 0.3269 | −0.28 |

La baseline est mesurée sur son test 2017, la v2 sur le holdout 2025 : les jeux diffèrent, la comparaison est donc indicative.

**Configuration retenue** : exp_002 : RandomForest balanced : n_estimators=200, max_depth=10, min_samples_leaf=10, class_weight="balanced"

**Seuil de décision utilisé** : 0,5 

## Trade-off explicité au métier

Avec v2, Pyrenex détecte 716 défauts sur 1103, contre environ 55 avec le modèle 2017. En contrepartie, 1474 bons clients sont signalés à tort, soit environ 2 fausses alertes par défaut rattrapé, que les analystes devront vérifier à la main. Comme un défaut coûte bien plus cher qu'une vérification, ce compromis est favorable pour la banque.

## Précautions avant mise en production

- Vérifier que le **schéma d'entrée** en production correspond exactement
  au schéma d'entraînement (cf. `pyrenex_risk_v2.json` → `feature_columns`)
- **Arbitrer le seuil de décision** avec l'équipe crédit : le seuil actuel (0,5)
  produit environ 2 fausses alertes par défaut détecté. L'arbitrage n'a pas
  encore eu lieu, il reste à faire (prévu en M1-B2).
- Mettre en place un **monitoring** dès le déploiement (cf. M5/M6) : les données
  ont déjà changé entre 2017 et 2025 (taux de défaut de ~15 % à 18,4 %,
  apparition de valeurs manquantes).
- Surveiller les **variables sensibles** identifiées dans l'EDA (`home_ownership`,
  `emp_length`, `annual_inc`) — risque de disparate impact à auditer (M2/M7)

## Recommandation

✅ **Remplacer Pyrenex-risk-v1** par v2 —
Ce compromis est favorable pour Pyrenex, la v2 détecte plus de défauts qui coûtent plus cher qu'une simple vérification (rappel défaut 65 % contre 5 %, F1 macro 0,61 contre 0,50).
F1 macro passe de 0,50 à 0,61, principalement grâce à `class_weight="balanced"`, au prix d'un recul de la précision défaut de 0,61 à 0,33.

---

*Signé : Rémy Rauflet, FastIA, le 2026-12-02*

---

## Seuil

> À remplir au challenge seuil de M1-B2 (tâche 8, énoncé dans le README du
> repo M1-B2) : 5 lignes. Seuil retenu et pourquoi (coût 5:1), ce qu'il coûte
> en refus, ce qu'a donné le holdout, ce que l'accuracy cache ici.

…
