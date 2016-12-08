# **OLVoyage**
### _Par Rémi MAFAT, Aldric POUGET, Paul-Emile Dymarski, Adriano ASSANTE_
Difficultés rencontrées, points techniques intéressants, démarches employées.

## Rapport 1 - Meilleur employé - par Rémi MAFAT
J'ai découvert la clause ROWNUM que j'ai dû apprendre à utiliser. Même si finalement je ne l'ai pas utilisé, et ai préféré utiliser une sous-requête dans le HAVING pour ne sélectionner que le meilleur employé.

## Rapport 3 - Première réservation effectuée - Par Rémi MAFAT
Utilisation d'une sous-requête pour trouver la date de réservation la plus ancienne.
Pas de difficultés particulières.

## Rapport 4 - Titres d'abonnement - Par Rémi MAFAT
Cette requête m'a demandé du temps avant de bien maîtriser la gestion des dates et de son format dans la clause CASE.
Une autre subtilité résidait dans le FULL OUTER JOIN lors de la jointure de la table T_PASS, de manière à ce que tous les clients soient affichés.

## Rapport 5 - Top-5 des trains - Par Rémi MAFAT
Il a fallu utiliser une sous-requête dans le FROM avec son ORDER BY, de manière à bien utiliser la clause ROWNUM.

## Rapport 9 - Vitesse moyenne d'un train - Par Rémi MAFAT
La difficulté rencontrée lors de cette requête, a été de réaliser le calcul de la vitesse en km/h.
Pour cela j'ai d'abord converti la durée du trajet en minutes, puis en heures.
Enfin j'ai arrondi la vitesse à l'entier près.

## Rapport 10 - Réservations Seniors de janvier 2017 - Par Rémi MAFAT
Pour cette requête, l'important était de bien préciser les différentes conditions, notamment en ce qui concerne le mois à prendre en compte, et la fait que l'abonnement ne soit pas périmé.

## Rapport 11 - Trains de Paris - Par Rémi MAFAT
Les particularités ont été de calculer les tarifs avec les réductions dues aux abonnements, et l'utilisation du CROSS JOIN.

## Rapport 12 - Popularité des abonnements - par Rémi MAFAT
Pas de difficultés particulières, il fallait penser à bien trier les résultats par nombre de clients abonnés.

## Rapport 13 - Billets des moins de 25 ans - Par Rémi MAFAT


