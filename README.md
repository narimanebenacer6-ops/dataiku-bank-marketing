# Prédire la souscription d'un client à une offre bancaire avec Dataiku

**Projet personnel de Data Science** · Dataiku DSS · Machine Learning · Data Visualisation

![Flow du projet](01_flow.png)

---

## En résumé

| | |
|---|---|
| **Question métier** | Quels clients ont le plus de chances de souscrire à un dépôt à terme après un appel ? |
| **Données** | 41 188 clients, 21 variables (jeu public UCI Bank Marketing) |
| **Meilleur modèle** | Random Forest, **ROC AUC = 0.802** |
| **Résultat clé** | Un client déjà contacté lors d'une campagne précédente souscrit **7 fois plus** (64 % contre 9 %) |
| **Outil** | Dataiku DSS (Prepare recipe, Charts, Dashboard, AutoML) |

---

## Le contexte

Une banque portugaise appelle ses clients pour leur proposer un dépôt à terme. Seulement **11 % d'entre eux acceptent**. Chaque appel coûte du temps aux conseillers.

Mon objectif : aider la banque à **mieux cibler ses appels**, en identifiant les profils qui souscrivent le plus et en construisant un modèle qui prédit la souscription.

---

## Ma démarche

### 1. Import et nettoyage des données

J'ai importé le fichier brut dans Dataiku, puis créé une recette **Prepare** avec 3 nouvelles colonnes :

| Colonne créée | Rôle |
|---|---|
| `souscrit` | Cible du modèle : 1 si le client a souscrit, 0 sinon |
| `deja_contacte` | 1 si le client a été contacté lors d'une campagne précédente, 0 sinon |
| `tranche_age` | Regroupe l'âge en 5 tranches (18-25, 26-35, 36-45, 46-60, 61+) |

J'ai gardé les valeurs `unknown` comme une catégorie à part entière, car elles peuvent porter une information.

### 2. Analyse visuelle

J'ai construit 3 graphiques sur **l'ensemble des 41 188 lignes** (et non sur l'échantillon par défaut de 10 000 lignes, qui donnait des résultats faussés), puis je les ai réunis dans un dashboard.

![Dashboard](03_dashboard.png)

### 3. Modélisation

J'ai entraîné et comparé deux modèles avec l'AutoML de Dataiku :

| Modèle | ROC AUC |
|---|---|
| **Random Forest** | **0.802** |
| Logistic Regression | 0.797 |

Répartition : 32 951 lignes pour l'entraînement, 8 237 pour le test.

![Résultats du modèle](06_resultats_modele.png)

---

## Ce que j'ai découvert

**1. Le contact précédent est le meilleur signal**

Les clients déjà contactés lors d'une campagne précédente souscrivent à environ **64 %**, contre **9 %** pour les autres.

![Taux par contact précédent](04_taux_contact_precedent.png)

**2. Les seniors et les jeunes sont les plus réceptifs**

Les 61 ans et plus souscrivent à environ **45 %**, les 18-25 ans à environ **21 %**. Les 36-60 ans sont les moins réceptifs (8 à 10 %).

![Taux par tranche d'âge](02_taux_par_age.png)

**3. Appeler plus ne veut pas dire vendre plus**

Mai est le mois avec le plus d'appels, mais le taux de souscription le plus faible (environ **6 %**). En mars, décembre, septembre et octobre, il dépasse **44 %**.

![Taux par mois](05_taux_par_mois.png)

**4. Le contexte économique compte beaucoup**

Les variables les plus importantes pour le modèle sont des indicateurs économiques : taux d'emploi (`emp.var.rate`), taux Euribor 3 mois (`euribor3m`) et nombre d'employés (`nr.employed`).

---

## Mes choix méthodologiques

- **J'ai retiré la variable `duration`** (durée de l'appel). On ne la connaît qu'après l'appel, donc l'utiliser serait une **fuite de données** : le modèle aurait l'air excellent mais serait inutilisable en réalité.
- **J'ai choisi le ROC AUC plutôt que l'accuracy.** Avec seulement 11 % de "oui", un modèle qui répond toujours "non" aurait 89 % d'accuracy sans rien prédire.
- **J'ai vérifié l'échantillonnage des graphiques.** Les données sont triées par date, donc les 10 000 premières lignes ne représentaient que les premiers mois.

---

## Recommandations pour la banque

1. **Rappeler en priorité** les clients déjà contactés lors d'une campagne précédente.
2. **Cibler davantage** les 61 ans et plus et les 18-25 ans.
3. **Mieux répartir les campagnes** dans l'année au lieu de concentrer les appels en mai.
4. **Utiliser le score du modèle** pour classer les clients et appeler d'abord les plus prometteurs.

---

## Données

Jeu de données public : [UCI Machine Learning Repository, Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) (Moro, Cortez et Rita, 2014).

---

## Contact

**Narimane Benacer**, Data Analyst / Data Scientist

Diplômée d'un Master 2 en Ingénierie Mathématique pour la Science des Données (Université de Lorraine)

[LinkedIn](https://www.linkedin.com/in/narimane-benacer-57626533a/) · [Portfolio](https://narimanebenacer6-ops.github.io/) · [GitHub](https://github.com/narimanebenacer6-ops)benacer6-ops.github.io/) · [GitHub](https://github.com/narimanebenacer6-ops)
