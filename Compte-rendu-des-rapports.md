# **OLVoyage**
### _Par Rémi MAFAT, Aldric POUGET, Paul-Emile Dymarski, Adriano ASSANTE_
Difficultés rencontrées, points techniques intéressants, démarches employées.

## Rapport 1 - Meilleur employé - _par Rémi MAFAT_
J'ai découvert la clause ROWNUM que j'ai dû apprendre à utiliser. Même si finalement je ne l'ai pas utilisé, et ai préféré utiliser une sous-requête dans le HAVING pour ne sélectionner que le meilleur employé.

## Rapport 2 - Acheteurs réservistes sans billet - _par Paul-Emile DYMARSKI_
Quelques jointures et une clause WHERE sans trop de difficultés.

## Rapport 3 - Première réservation effectuée - _Par Rémi MAFAT_
Utilisation d'une sous-requête pour trouver la date de réservation la plus ancienne.
Pas de difficultés particulières.

## Rapport 4 - Titres d'abonnement - _Par Rémi MAFAT_
Cette requête m'a demandé du temps avant de bien maîtriser la gestion des dates et de son format dans la clause CASE.
Une autre subtilité résidait dans le FULL OUTER JOIN lors de la jointure de la table T_PASS, de manière à ce que tous les clients soient affichés.

## Rapport 5 - Trajets effectués - _par Paul-Emile DYMARSKI_
Des difficultés pour concaténer les heures avec les stations, utilisation de TO_CHAR pour les dates.

## Rapport 6 - Statistiques - _par Adriano ASSANTE_
La difficulté ici était de bien utiliser les fonctions "COUNT()" dans un même "SELECT". Pour cette requête j'ai rencontré quelques problèmes, en particulier lorsqu'il fallait compter le nombres d'abonnements totaux sans compter les abonnements périmés

## Rapport 7 - Top-5 des trains - _Par Rémi MAFAT_
Il a fallu utiliser une sous-requête dans le FROM avec son ORDER BY, de manière à bien utiliser la clause ROWNUM.
Aussi, il fallait préciser le format des dates avec les heures et minutes.

## Rapport 8 - Client sans abonnement - _par Paul-Emile DYMARSKI_
Rapport simple, aucune difficulté apparente.

## Rapport 9 - Vitesse moyenne d'un train - _Par Rémi MAFAT_
La difficulté rencontrée lors de cette requête, a été de réaliser le calcul de la vitesse en km/h.
Pour cela j'ai d'abord converti la durée du trajet en minutes, puis en heures.
Enfin j'ai arrondi la vitesse à l'entier près.

## Rapport 10 - Réservations Seniors de janvier 2017 - _Par Rémi MAFAT_
Pour cette requête, l'important était de bien préciser les différentes conditions, notamment en ce qui concerne le mois à prendre en compte, et la fait que l'abonnement ne soit pas périmé.

## Rapport 11 - Trains de Paris - _Par Rémi MAFAT_
Les particularités ont été de calculer les tarifs avec les réductions dues aux abonnements, et l'utilisation du CROSS JOIN.

## Rapport 12 - Popularité des abonnements - _par Rémi MAFAT_
Pas de difficultés particulières, il fallait penser à bien trier les résultats par nombre de clients abonnés.

## Rapport 13 - Billets des moins de 25 ans - _Par Rémi MAFAT_
En plus d'utiliser un certains nombre de jointures, il fallait beaucoup manipuler les dates : une clientèle d'un certain âge, qui doit avoir réservé son billet 20 jours avant son départ, départ qui se trouve sur une certaine période.

## Rapport 14 - Places disponibles - _Par Rémi MAFAT_
J'ai d'abord du faire plusieurs essais pour comprendre les différents liens entre les tables en ce qui concerne le nombre de places des trains.

## Rapport 15 - Organigramme - _Par Rémi MAFAT et Aldric Pouget_
Après avoir réussi à indenté les différents noms des employés, j'ai utilisé une sous-requête en FULL OUTER JOIN afin d'afficher tous les employés (sauf le dirigeant qui ne s'occupe pas des réservations), même ceux n'ayant pas réussi à réaliser de ventes. Dans cette sous-requête j'ai appelé la fonction permettant de compter le nombre de réservations réalisées par chaque employé.

## Rapport 16 - Augmentation des coordinateurs - _par Paul-Emile DYMARSKI_
Difficulté pour la sous-requête avancée et surtout pour la compréhension de l'énoncé.

## Rapport 17 - Paiement des réservations - _Par Rémi MAFAT_
Après avoir compris que dans cette requête il fallait utiliser un UPDATE pour modifier certaines données, j'ai utilisé une importante sous-requête pour faire le calcul du prix d'une réservation qui est en fait la somme des prix de chaque ticket de la réservation, tous plus ou moins impactés par les augmentations dues à la classe du train, et par les réductions dues aux abonnements. Pour ces augmentations ou réductions de prix, j'ai du utilisé un NVL au cas où la valeur est nulle, mais également un CASE afin de savoir grâce à un modèle de date indiquant le jour de la semaine, si l'on devait appliquer les réductions de la semaine ou du week end. Enfin, j'ai du penser à faire un FULL OUTER JOIN afin que tous les billets d'une réservation soient pris en compte, même lorsqu'il n'y a pas d'abonnements, et donc de réductions.
Enfin,  j'ai affiché un maximum d'informations importantes pour le rapport HTML d'une réservation, et notamment le détail de chaque billet.
L'utilisation d'entrées de valeurs à l'aide des "&" était très importante dans cette requête.

## Génération des rapports HTML - _Par Rémi MAFAT_
Cette partie m'a demandé beaucoup de temps et de recherche pour bien comprendre de quelle façon il fallait procéder pour formater la requête et faire en sorte que les résultats s'affiche correctement sur le fichier HTML créé automatiquement.
