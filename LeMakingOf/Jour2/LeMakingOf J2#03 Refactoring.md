# Jour2, Refactoring

La VM s'est mise en pause pendant la nuit lorsque j'ai suspendu l'hôte. Je la redémarre, je redémarre le serveur et j'ai une mauvaise surprise.
 
[[images/httpserver-fail-j2.png]]

C'est gentil de m'indiquer la ligne de code qui lève l'exception. J'aurais préféré avoir la cause de l'erreur mais bon. Heureusement, le problème est déjà référencé sur [Stackoverflow (ExpressJS - throw er Unhandled error event)](http://stackoverflow.com/questions/16827987/expressjs-throw-er-unhandled-error-event) et il semble totalement évident pour tout le monde que la cause du problème et que l'interface est déjà bindée. Je suppose que c'est le problème de newbie numéro 1.

Effectivement, la mise en pause n'a pas arrêté la machine. Elle s'est réveillée avec tous les process en l'état et donc j'ai déjà un http-server qui tourne, mais dans un shell que je n'ai plus. Donc on va le killer. 

D'une manière générale, les traces et les logs de l'outillage ne sont pas d'une grande aide. 

&nbsp;

Revenons à notre factory. La première étape va être de refactorer la création des briques.

Je veux remplacer ce bout de code du contrôleur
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
Notez qu'on doit maintenant déclarer un paramètre de plus pour que la factory soit injectée dans le contrôleur à sa création.

L'expression *controller('bricksController', function($scope)* devient *controller('bricksController', function($scope, bricksFactory)*.

&nbsp;

[[Lire la suite|LeMakingOf J2#04 Première factory]]