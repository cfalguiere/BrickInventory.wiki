Le [tutorial ](http://www.toptal.com/angular-js/a-step-by-step-guide-to-your-first-angularjs-app) qui m'a servi de base est un bon point de départ car c'est un tableau qui liste des courses de F1. 

[[images/app-exemple.png]]

C'est à peu près ce à quoi je veux arriver, sauf que j'ai des briques, une structure de données plus simple et pas de service externe pour fournir les données. Je peux embarquer la liste des briques et leur description dans l'application.

Cet exemple est constitué d'une page HTML qui agit comme vue principale et un contrôleur. La vue définie le layout HTML. Le controleur fourni les callbacks associés à la vue. 

Le squelette [angular-seed](https://github.com/angular/angular-seed) est structuré un peu différement avec des vues séparées. Je vais ignorer ce concept pour le moment car l'application n'a qu'une page. Je laisse aussi de côté les directives pour le moment.

Le contrôleur initialisera les données du modèle. Ce sera un point à revoir, mais pour l'instant je croise des exemples de service, de factories, de provider et tout cas n'est pas très clair. En plus, les implémentations ne sont pas directement réutilisables car je n'ai pas de service.


## La présentation HTML

Angular fourni des directives qui permettent de composer facilement un tableau. *ng-repeat* permet de déclarer un itérateur utilisé sur chaque ligne lorsque l'on utilise *brick*. 

```html
  <table>
    <tbody>
      <tr ng-repeat="brick in bricksList">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.quantity}} </td>
      </tr>
    </tbody>
  </table>
```
La notation {{ }} permet de substituer la valeur de la valeur de la variable. 

La variable brickList est dans le scope de l'application définie dans le body et ce fragment est géré par le contrôleur nommé bricksController.

```html
<body ng-app="BrickInventoryApp" ng-controller="bricksController" >
 <table class="table">
      <tr ng-repeat="brick in bricksList">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.quantity}} </td>
      </tr>
    </tbody>
  </table>
```

L'application  BrickInventoryApp est définie dans et elle doit lister les modules qui sont lui sont attachés. 

```javascript
// app.js
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers'
]);
```

Un de ces modules est BrickInventoryApp.controllers qui contient le controleur bricksController.

```javascript
// controller.js
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
    
    $scope.bricksList = [ 
      { itemId:"9581-1", itemName:"WeDo Robotics USB Hub", quantity: 1 },
      { itemId:"3003", itemName:"Brick 2 x 2", quantity: 2 } ];
      
});
```

Ce contrôleur pour le moment se contente initialiser la variable brickList utilisé dans l'itération. Le $scope est passé par injection de dépendance au moment de l'initialisation du contrôleur.




## La vue HTML complète

```
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Brick Inventory</title>
</head>

<body ng-app="BrickInventoryApp" ng-controller="bricksController" >

  <!-- table qui affiche les données -->

  <script src="bower_components/angular/angular.js"></script>
  <script src="bower_components/angular-route/angular-route.js"></script>
  <script src="app.js"></script>
  <script src="controllers.js"></script>
</body>
</html>
```

[[images/app-j1-v1.png]]