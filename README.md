# Où viser aux fléchettes ?

**Florent Seydoux et Aurélien Roche - Recherche 2**

Lorsque l’écart-type du lancer vaut 60 mm, le score espéré passe de **10,22** au centre du triple 20 à **12,43** points avec la visée optimisée, soit **+21,6 %**.

![Score espéré à σ = 60 mm](figures/heat60.png)

## Reproduire les résultats

Depuis le dossier du dépôt, avec Python 3.11 ou plus récent :

    python -m pip install -r requirements.txt
    python -m notebook

Ouvrir [le notebook](optimisation_flechettes.ipynb), puis exécuter toutes les cellules. Le notebook recalcule l'optimisation, régénère [le CSV](data/resultats.csv) et affiche les cartes et courbes calculées.

- [Script de l’oral (10 minutes)](Oral_10_minutes.md) · répartition Florent / Aurélien
- [Figures du projet](figures/)
- Présentation de recherche, 12 diapositives · [PDF](presentation/Optimisation_flechettes.pdf) · [PowerPoint](presentation/Optimisation_flechettes.pptx)
- Synthèse pour l’oral, une diapo · [PDF](presentation/Synthese_une_diapo.pdf) · [PowerPoint](presentation/Synthese_une_diapo.pptx)

## Méthode et limites

Le chapitre 4 du cours, *Gradient Methods*, p. 6–8, introduit la direction de plus forte descente. Le projet minimise l’opposé du score espéré avec projection, réduction du pas et 61 départs. Le balayage indépendant sur grille trouve environ 0,18 point de plus à σ = 3 mm. Les scores sont des espérances sous un modèle gaussien isotrope sans biais.

## Sources

- [Tibshirani, Price et Taylor (2011), A Statistician Plays Darts](https://academic.oup.com/jrsssa/article-abstract/174/1/213/7077695)
- [WDF, Playing and Tournament Rules, rév. 20, §4.01](https://site.dartswdf.com/wp-content/uploads/2020/05/2018-02-28_WDF_Playing_and_Tournament_Rules_rev20.pdf)
