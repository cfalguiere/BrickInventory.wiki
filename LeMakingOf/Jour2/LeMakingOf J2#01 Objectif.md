# Jour2, l'objectif

C'est toujours difficile de rentrer dans un nouvel écosystème. On retrouve des concepts connus parce qu'ils sont partagés avec d'autres langages. Mais il faut aussi s'habituer à d'autres écosystèmes, des nouveaux termes, les mêmes termes qui ont un sens subtillement différent, des nouveaux outils.

Par exemple, j'ai l'habitude de travailler en TDD. Mais là il faut que je commence par comprendre comment on lance les tests. 

Jasmine est le framework de BDD en Javascript. Le code des tests n'est pas un gros souci, ça ressemble (c'est ?) du RSpec. Mais je n'ai pas la moindre idée de comment lancer les tests. Oui je sais la doc. Sauf que la doc d'[Angular-Seed](https://github.com/angular/angular-seed) indique de lancer npm test ... et ça plante. 

Pas beaucoup plus de chance avec grunt test qui veut un Gruntfile que je n'ai pas, ou avec le lancement de jasmine directement avec jasmine-node. 

On verra ça plus tard dans la journée. Pour le moment, j'ai besoin de comprendre les concepts d'AngularJS pour comprendre comment faire mon application.

&nbsp;

Habituée à Java, ma première intention a été de faire une couche service. 

A l'évidence, le repository de briques n'est pas lié aux vues qui l'affichent et aux contrôleurs attachés à ces vues. Les données du modèle et les données devraient être obtenues d'un service.ô

Les tutoriaux s'arrêtent souvent au contrôleur, et quand un service est mis en place c'est souvent a minima et pour wrapper un service REST.

Dès qu'on commence à regarder du côté de la modélisation et des services, on tombe sur la discussion factory vs services, voire même vs provider. 

Donc voilà les objectifs :

- factory et services pour gérer les filters sur les couleurs et les formes
- les tests unitaires

[[Lire la suite|LeMakingOf J2#02 Design]]
