# Jour 1, Premier callback

Un bouton est ajouté sur la page. Lorsqu'on clique sur ce bouton, le compteur de la pièce est incrémenté.
 
[[images/app-j1-v2.png]]

Le bouton utilise une directive ng-click qui associe la fonction *found()* au click sur le bouton Found. L'affichage est aussi modifié pour afficher le compteur.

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

Le contrôleur est modifié pour initialiser le compteur et implémenter la fonction found.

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

[[images/app-j1-v2-alert.png]]
[[images/app-j1-v2-inc.png]]