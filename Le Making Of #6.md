# Jour2, Premiere factory 

## L'objectif d'aujourd'hui

C'est toujours difficile de rentrer dans un nouvel écosystème. On retrouve des concepts connus parce qu'ils sont partagés avec d'autres langages. Mais il faut aussi s'habituer à d'autres écosystèmes, des nouveaux termes, les mêmes termes qui ont un sens subtillement différent, des nouveaux outils.

Par exemple, j'ai l'habitude de travailler en TDD. Mais là il faut que je commence par comprendre comment on lance les tests. Jasmine est le framework de BDD en Javascript. Le code des tests n'est pas un gros souci, ça ressemble (c'est ?) du RSpec. Mais je n'ai pas la moindre idée de comment lancer les tests. Oui je sais la doc. Sauf que la doc d'[Angular-Seed](https://github.com/angular/angular-seed) indique de lancer npm start ... et ça plante. Pas beaucoup plus de chance avec grunt test qui veut un Gruntfile que je n'ai pas, ou avec le lancement de jasmine directement avec jasmine-node. On verra ça plus tard. Pour le moment, j'ai besoin de comprendre les concepts d'AngularJS.

## Vous prendrez une factory ou un service ?

En bon dévelopeur Java, ma première intention a été de faire une couche service. A l'évidence, le repository de briques n'est pas lié aux vues qui l'affichent et aux contrôleurs attachés à ces vues. Les données du modèle et les données devraient être obtenues d'un service.

Les tutos de base s'arrêtent souvent au controlleur, et quand un service est mis en place c'est souvent a minima et pour wrapper un service REST.

Dès qu'on commence à regarder du côté de la modélisation et des services, on tombe sur la discussion factory vs services, voire même vs provider. C'était un peu obscur pour moi, jusqu'a ce que je trouve cet article très clair (et en français !) [Les différentes façons de créer un service avec AngularJS ](http://www.frangular.com/2012/12/differentes-facons-de-creer-un-service-angularjs.html).

Après ça mon design est plus clair : 

- pour la liste des briques j'ai seulement besoin de fournir un objet liste. Je peux simplement faire une factory
- pour la gestion des couleurs et des formes, je vais plutôt implémenter des opérations de conversion code / nom par exemple et là j'ai besoin d'un service

## Remise en route

La VM s'est mise en pause pendant la nuit lorsque j'ai suspendu l'hôte. Je la redémarre, je redémarre le serveur et j'ai une mauvaise surprise.
 
[[images/httpserver-fail-j2.png]]

C'est gentil de m'indiquer la ligne de code qui lève l'exception. J'aurais préféré avoir la cause de l'erreur mais bon. Heureusement, le problème est déjà référencé sur [Stackoverflow (ExpressJS - throw er Unhandled error event)](http://stackoverflow.com/questions/16827987/expressjs-throw-er-unhandled-error-event) et il semble totalement évident pour tout le monde que la cause du problème et que l'interface est déjà bindée. Je suppose que c'est le problème de newbie numéro 1.

Effectivement, la mise en pause n'a pas arrêté la machine. Elle s'est réveillée avec tous les process en l'état et donc j'ai déjà un http-server qui tourne, mais dans un shell que je n'ai plus. Donc on va le killer. 

D'une manière générale, les traces et les logs de l'outillage ne sont pas d'une grande aide. 

## Et une factory pour la petite dame !


- créer la factory
- utiliser la factory depuis le contrôleur
- ajouter la factory au module
- ajouter le fichier à télécharger

Je veux remplacer ce bout de code 
```javascript
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
      $scope.bricksList = [ 
      { itemId:"9581-1", itemName:"WeDo Robotics USB Hub", quantity: 1, count: 0, show: true },
      { itemId:"3003", itemName:"Brick 2 x 2", quantity: 2, count: 0, show: true } ]
```
par un appel à la factory

```javascript
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope, bricksFactory) {
      $scope.bricksList = bricksFactory;
```

Notez qu'il faut aussi ajouter la factory dans les variables passées par injection. L'expression *controller('bricksController', function($scope)* devient *controller('bricksController', function($scope, bricksFactory)*.

Au passage, cette expression revient à écrire
```javascript
//créer un module 
var brickInventoryApp = angular.module('BrickInventoryApp.controllers', [])
// créer la fonction contrôleur
var bricksControllerFct = function($scope, bricksFactory) { ... }
// enregistrer cette fonction comme contrôleur dans le module
brickInventoryApp.controller('bricksController', controllerFct)
```

Comme la fonction sera évaluée plus tard, bricksFactory est juste un nom de paramètre de la fonction. La factory sera crée par le système d'injection de dépendance au moment où quelqu'un en aura besoin, mise dans le contexte et injectée dans l'objet qui en aura besoin, ici le contrôleur. Ce sont les noms tels que 'BrickInventoryApp.controllers', 'bricksController' ou 'bricksFactory' qui permettent de retrouver les objets à injecter.

Notez le plan de nommage qui est usuel
- le module porte le nom de l'app + le type de composant, ici controller
- le controleur s'appelle xController
- je ne suis pas très sure de l'usage des minuscules/majuscules sur les noms de objets du contexte

La factory suit le même plan : 

```javascript
angular.module('BrickInventoryApp.factories', [])
  .factory('bricksFactory', function() {

    var brickList = [];
            
    function buildBrick(id, name, qty, colorId) {
       return { 
        itemId: id,
        itemName: name,
        quantity: qty,
        colorId: colorId,
        count: 0,
        show: true 
      };
    }
    
    brickList.push(buildBrick("9581-1", "WeDo Robotics USB Hub", 1, 0));
    brickList.push(buildBrick("9583-1", "WeDo Robotics Motion Sensor", 1, 0));
    brickList.push(buildBrick("9584-1", "WeDo Robotics Tilt Sensor",	1, 0));
    brickList.push(buildBrick("970c00", "Hips and Legs",	1, 88));
    brickList.push(buildBrick("3010", "Brick 1 x 4",	2, 5));
    brickList.push(buildBrick("3003", "Brick 2 x 2", 2, 5));
    
    return brickList;
});
```

Cette fonction initialise une liste de brique et la retourne comme objet crée par la factory. J'aurai pu faire un objet Brick, mais pour l'instant ça ne me sert pas vraiment donc faisons simple.

Je n'ai pas encore décidé d'un plan de nommage et je suis les exemples. J'ai décidé de faire au plus simple et la factory est dans un fichier factories.js dans la racine. D'une manière générale, je préfère les organisations fonctionnelles et je reverrai ça plus tard.


Il faut ajouter le module de la factory à l'application 

```javascript
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers',
  'BrickInventoryApp.factories'
]);
```

et le fichier supplémentaire dans les ressources de la page 

```html
  <script src="app.js"></script>
  <script src="controllers.js"></script>
  <script src="factories.js"></script>
</body>
</html>
```

On passe forcément pas une période ça : 

[[images/app-j1-v2-fail.png]]

Comme il n'y a pas beaucoup de code, on arrive par élimination à trouver le point où le javascript a planté mais ça reste quand même un peu barbant. Prochaine étape, faire marcher les tests.

Et finalement la même chose qu'avant ... mais c'était le but du refactoring.

[[images/app-j2-v1-fail.png]]

