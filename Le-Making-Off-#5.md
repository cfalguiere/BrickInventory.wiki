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

Le contrôleur est modifié pour initialiser le compteur et implémenter la fonction found. Dans un premier temps, on va simplement afficher une alerte quand l'événement est reçu.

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

## Masquage de la ligne quand le compte est atteint

Dans une itération, une ligne peut être facilement masquée en utilisant ng-show. Cette directive est basée sur l'attribut *show* de la brique.

```html
    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="brick.show">
```

Quand au contrôleur, il est modifié pour initialiser l'attribut show et pour changer sa valeur lorsque l'utilisateur déclenche la fonction found.

```javascript
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
    
    $scope.bricksList = [ 
      { itemId:"9581-1", itemName:"WeDo Robotics USB Hub", quantity: 1, count: 0, show: true },
      { itemId:"3003", itemName:"Brick 2 x 2", quantity: 2, count: 0, show: true } ];
 
    $scope.found = function(brick) {
      brick.count++;
      brick.show = (brick.count < brick.quantity);
    };
});
```