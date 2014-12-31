# Jour 1, Premier callback


Pour le moment, la tableau affiche une liste de briques. Pour faire ce que l'on veut, il faut ajouter un compteur et un bouton qui va déclencher l'opération d'incrémentation. C'est le contrôleur qui va réaliser l'incrémentation.

Le schema ci-dessous monre comment la vue et le contrôleur vont interagir.

[[images/design-v2.png]]

&nbsp;

Tout d'abotd ajouter un bouton sur la page.
 
Le bouton utilise une directive *ng-click* qui associe la fonction *found()* au click sur le bouton Found. L'affichage est aussi modifié pour afficher le compteur par rapport à la quantité à atteindre.

```html
<!-- index.html -->
    <tbody>
      <tr ng-repeat="brick in bricksList">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.count}}/{{brick.quantity}} </td>
	<td><button class="btn btn-default" ng-click="found(brick)">Found</button></td>
      </tr>
    </tbody>
```

Voilà le résultat

[[images/app-j1-v2.png]]

&nbsp;

Le contrôleur est aussi modifié pour initialiser le compteur et implémenter la fonction *found*. Dans un premier temps, on va simplement afficher une alerte quand l'événement est reçu pour vérifier que le bouton marche.

```javascript
// controllers.js
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
    
    $scope.bricksList = [ 
      { itemId:"9581-1", itemName:"WeDo Robotics USB Hub", quantity: 1, count: 0 },
      { itemId:"3003", itemName:"Brick 2 x 2", quantity: 2, count: 0 } ];
 
    $scope.found = function(brick) {
        brick.count++;
        alert("Found " + brick.itemName);
    };
});
```

Après un redémarrage, si on reclique sur la brique rouge qui est en 2 exemplaires, une alerte apparaît 
[[images/app-j1-v2-alert.png]]

et après l'alerte le compteur passe à 1
[[images/app-j1-v2-inc.png]]

&nbsp;

C'est une première étape, mais pour terminer feature, il faut cacher la ligne une fois qu'elle est complète pour faciliter la tâche de l'utilisateur (l'utilisateur c'est moi alors je le soigne).

[[Lire la suite|LeMakingOf J1#18 Masquer les lignes]]
