# Jour 1, Hello AngularJS


L'objectif dans un premier temps est de comprende comment faire la liste des briques.

Le [tutorial ](http://www.toptal.com/angular-js/a-step-by-step-guide-to-your-first-angularjs-app) qui m'a servi de base est un bon point de départ car c'est un tableau qui liste des scores de pilotes de F1. 

[[images/app-driver.png]]

C'est à peu près ce à quoi je veux arriver, sauf que j'ai des briques, une structure de données plus simple et pas de service externe pour fournir les données. Je peux embarquer la liste des briques et leur description dans l'application.

Cet exemple est constitué d'une page HTML qui agit comme vue principale et un contrôleur

- La vue définie le layout HTML
- Le controleur fourni les callbacks associés à la vue et s'occupera pour le moment de toute la gestion du modèle

Le squelette [angular-seed](https://github.com/angular/angular-seed) est structuré un peu différement avec des vues séparées. Je vais ignorer ce concept pour le moment car l'application n'a qu'une page. 

L'objectif ressemble à ça

[[images/design-v0.png]]

Tout d'abord voyons comment les différents composants s'assemblent.

[[Lire la suite|LeMakingOf J1#12 Les modules]]


