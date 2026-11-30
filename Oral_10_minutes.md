# Script de l’oral — 10 minutes

**Florent Seydoux et Aurélien Roche — Recherche 2**

Projeter la [diapo de synthèse](presentation/Synthese_une_diapo.pdf) pendant tout l’oral. Le texte est prévu en français, avec une diapo en anglais. Les temps sont des repères de répétition. Les indications entre crochets correspondent aux moments où montrer une zone de la diapo ou laisser une pause.

## 0:00–1:10 · Florent — La question de départ

« Si vous jouez aux fléchettes et que vous voulez marquer le plus de points possible, où visez-vous ? [Laisser quelques secondes.] Le triple 20 est une réponse naturelle. Si la fléchette y arrive, vous marquez 60 points. Mais cette zone fait seulement huit millimètres de large. Et si l’impact dévie vers les secteurs voisins, en restant dans l’anneau triple, le score peut tomber à 15 ou à 3.

On s’est donc posé la question qui donne son titre à la diapo : où viser lorsque le lancer est imprécis ? Pour y répondre, on compare deux stratégies : viser le centre du triple 20 ou choisir une autre position en fonction de sa dispersion. Notre objectif est de maximiser le score moyen sur un grand nombre de lancers. »

## 1:10–2:40 · Florent — Du barème au modèle de lancer

« On repère la cible dans un plan. Le centre est l’origine. L’axe vertical positif pointe vers le secteur 20, et les distances sont en millimètres. Notre variable de décision, mu, est la position que le joueur vise. On la cherche dans un carré allant de moins 170 à plus 170 millimètres sur chaque axe.

On définit une première fonction, S. Pour chaque point d’impact, elle renvoie le score du barème. Elle vaut par exemple 50 au centre, 60 dans le triple 20 et zéro hors de la cible. C’est une fonction qui change brutalement dès qu’on franchit une frontière.

Pour modéliser le lancer, on ajoute une erreur aléatoire au point visé. Cette erreur suit une loi gaussienne centrée. Centrée veut dire que le joueur ne dévie systématiquement d’aucun côté. On prend le même écart-type, sigma, dans les deux directions. Quand sigma augmente, les impacts se dispersent davantage autour de la visée. Nous testons cinq valeurs, de 3 à 60 millimètres. »

## 2:40–4:20 · Florent — L’objectif mathématique

« [Montrer la formule à gauche.] Pour une visée donnée, les impacts proches sont généralement plus probables que les impacts lointains. On calcule donc une moyenne pondérée des scores : chaque point d’impact possible contribue en fonction de sa densité de probabilité. Cette moyenne définit F sigma, le score espéré.

Dans l’intégrale, z désigne un point où la fléchette pourrait arriver. S de z est le nombre de points si elle y arrive. Le facteur gaussien dépend de la différence entre z et mu. En changeant mu, on déplace cette gaussienne sur la cible. Si elle couvre des régions qui rapportent davantage en moyenne, F sigma augmente.

Cette opération est une convolution. Elle lisse la fonction de score : le barème a des sauts, mais son espérance varie de façon lisse avec le point visé. On peut donc calculer une direction dans laquelle le score moyen augmente. En pratique, on représente la cible sur une grille de 1 millimètre et on calcule le champ de scores avec une transformée de Fourier rapide. »

## 4:20–6:35 · Aurélien — La descente de gradient

« On utilise la méthode de plus forte descente du chapitre 4, pages 6 à 8. Comme notre problème demande de maximiser F sigma, on minimise son opposé, J. Descendre sur J revient donc à monter sur F sigma.

Prenons une itération. À partir de la visée actuelle, on évalue le score légèrement à gauche et à droite. L’écart entre les deux valeurs, divisé par deux millimètres, estime la variation sur l’axe horizontal. On fait pareil en haut et en bas pour l’axe vertical. On obtient ainsi les deux composantes du gradient. On propose de déplacer la visée dans la direction indiquée, avec une amplitude réglée par le pas.

Le pas est réduit de moitié si l’amélioration est insuffisante. Si la nouvelle visée sort du carré, on la projette dans le domaine. Enfin, le champ peut contenir plusieurs maxima locaux. On recommence donc depuis 61 points : le centre et trois couronnes de vingt points. On conserve la trajectoire qui aboutit au score le plus élevé.

Pour contrôler ce résultat, on calcule aussi le meilleur point parmi tous les nœuds de la grille. Ce balayage fournit une comparaison indépendante des points de départ et du choix du pas. [Marquer une courte pause avant les résultats.] »

## 6:35–8:35 · Aurélien — Lire la carte et interpréter le résultat

« [Montrer la carte à droite.] Ici on fixe sigma à 60 millimètres. Chaque pixel représente un point de visée possible. La couleur donne son score espéré, avec l’échelle en dessous. Le cercle repère le centre du triple 20. La croix repère la meilleure visée trouvée parmi les 61 essais.

Dans ce cas, la croix se situe environ 38 millimètres à gauche du centre et 19 millimètres en dessous. Le score espéré au triple 20 est de 10,22 points. Au point trouvé par l’algorithme, il passe à 12,43. L’écart, calculé avant arrondi, est de 2,20 points par lancer, soit environ 21,6 % de mieux. Sur trois fléchettes de même profil, cela représente environ 6,61 points de plus en moyenne.

Le gain est très faible pour le profil le plus précis. À l’inverse, quand la dispersion est élevée, une grande partie des impacts tombe loin de la zone qu’on vise. Il devient alors plus intéressant de choisir une position qui donne de meilleurs scores sur tout son voisinage. »

## 8:35–10:00 · Aurélien — Limites et conclusion

« Le contrôle sur grille illustre une limite de la méthode. À sigma égal à 3 millimètres, le meilleur nœud de la grille rapporte environ 0,18 point de plus que le meilleur résultat de la descente. Les points de départ influencent la solution obtenue. Pour les quatre autres valeurs testées, l’écart entre les deux calculs reste inférieur à 0,01 point.

Le modèle fait aussi des hypothèses sur le joueur. Un joueur réel peut avoir tendance à lancer trop bas, ou être plus dispersé horizontalement que verticalement. On pourrait estimer cette moyenne et cette dispersion à partir de lancers enregistrés, puis refaire le calcul avec ces paramètres. Enfin, on optimise un score moyen par lancer. Pour finir une partie de 501, le score restant et la règle du double changeraient l’objectif.

[Revenir au titre.] Notre réponse est donc que la bonne visée dépend de la précision du joueur. Le modèle explique pourquoi et la descente de gradient permet de proposer une visée concrète. »

## Repères pour la répétition

- **4:20** · Passer la parole à Aurélien.
- **6:35** · Montrer la carte et faire lire son échelle.
- **8:35** · Garder au moins une minute pour les limites et la conclusion.
- Si vous êtes en avance, prenez le temps de montrer comment une petite erreur autour du triple 20 peut changer le score. Si vous êtes en retard, raccourcissez l’exemple de la volée de trois lancers.

