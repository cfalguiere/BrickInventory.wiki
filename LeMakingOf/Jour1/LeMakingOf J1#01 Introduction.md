# Jour 1, le projet

&nbsp;

Après chaque session de [Devoxx4Kids](http://www.devoxx4kids.org/france/) avec des kits de robotique [Lego Wedo](http://www.devoxx4kids.org/france/ateliers/lego-wedo/) je dois ranger les kits car les boîtes ont été mélangées.

[[images/bricks.jpg]]

C'est une opération ennuyeuse : on prend la planche qui liste les pièces, on les cherche les pièces une par une dans un gros tas de pièces et on les range dans une boîte propre. Je fini toujours par me planter dans les comptes.

&nbsp;

Je rêve d'une application de reconnaissance d'image, mais dans l'intervalle j'ai eu une idée plus pragmatique. 

La galère c'est de chercher une pièce précise et de les compter. Si je pouvais les pointer au fur et à mesure que les trouve le travail serait plus simple pour moi et en plus je pourrais le faire sans trop d'attention.
 
&nbsp;

C'est un bon cas d'usage pour se mettre à AngularJS :

- un point de départ assez simple  mono-page avec une interface minimaliste qui permet d'avoir quelque chose en place rapidement
- des possibilité d'extension sur un peu ce qu'on veut : prise en compte d'autres types de kits comme Mindstorms, appel de service, responsive design desktop/mobile, gestion de la réappro des pièces manquantes, déploiement avec docker ...   
- Pas besoin de base de données dans un premier temps car le but est simplement de compter les pièces. ça simplifie les premiers déploiements

&nbsp;

A noter, c'est de l'Angular 1. 

&nbsp;

Donc voilà au travail. Vous me suivez ?

[[Lire la suite|LeMakingOf J1#02 Objectif]]

