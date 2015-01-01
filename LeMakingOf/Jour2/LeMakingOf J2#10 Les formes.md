# Jour2, Les formes

Il me reste deux fonctions principales pour que l'outil soit utilisable

- afficher les noms des couleurs : les codes 5 ou 88 pour rouge et marron ne sont pas très parlants 
- pouvoir filtrer sur les couleurs ou les formes : pour l'exemple j'ai mis 6 briques mais il y en a 67 variantes dans le kit

J'ai commencé par la gestion des couleurs, mais j'ai du aborder 2 difficultés en même temps. Donc je vais commencer par expliquer la gestion des formes.

Les briques peuvent être classées en plusieurs catégories, les briques, les axes, les capteurs, les minifigures. C'est un premier tri intéressant. 

Je n'ai pas de liste pré-établie. Ce concept n'est pas présent dans les données que j'ai téléchargé. Pour le moment je rajoute cette information à la main. 

Je vais avoir besoin 
- d'une liste déroulante pour afficher la liste des valeurs 
- d'une fonction dans le contrôleur qui change la valeur courante du filtre selon l'usage de la liste déroulante
- d'une fonction utilitaire pour déterminer la liste des valeurs de forme à partir des données de la liste des briques. C'est un service qui se chargera de ça.

&nbsp;

On va commencer par écrire mettre en place le filtre sur une liste prédéfinie.

[[Lire la suite|LeMakingOf J2#11 Ajout de la colonne]]