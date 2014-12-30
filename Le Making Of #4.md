# Jour 1, Premier contact avec AngularJS

Le [tutorial ](http://www.toptal.com/angular-js/a-step-by-step-guide-to-your-first-angularjs-app) qui m'a servi de base est un bon point de départ car c'est un tableau qui liste des courses de F1. 

[[images/app-driver.png]]

C'est à peu près ce à quoi je veux arriver, sauf que j'ai des briques, une structure de données plus simple et pas de service externe pour fournir les données. Je peux embarquer la liste des briques et leur description dans l'application.

Cet exemple est constitué d'une page HTML qui agit comme vue principale et un contrôleur. La vue définie le layout HTML. Le controleur fourni les callbacks associés à la vue. 

Le squelette [angular-seed](https://github.com/angular/angular-seed) est structuré un peu différement avec des vues séparées. Je vais ignorer ce concept pour le moment car l'application n'a qu'une page. Je laisse aussi de côté les directives pour le moment.

Le contrôleur initialisera les données du modèle. Ce sera un point à revoir, mais pour l'instant je croise des exemples de service, de factories, de provider et tout cas n'est pas très clair. En plus, les implémentations ne sont pas directement réutilisables car je n'ai pas de service REST.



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

La variable brickList est dans le scope de l'application *BrickInventoryApp* définie dans le body et ce fragment est géré par le contrôleur nommé *bricksController*.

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

L'application  BrickInventoryApp est définie dans le fichier app.js qui est le point d'entrée pour Angular et elle doit lister les modules qui sont lui sont attachés. 

```javascript
// app.js
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers'
]);
```

Un de ces modules est BrickInventoryApp.controllers qui contient le controleur bricksController. Il est dans un fichier différent, controller.js, mais il n'y a pas vraiment de contrainte. 

```javascript
// controller.js
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
    
    $scope.bricksList = [ 
      { itemId:"9581-1", itemName:"WeDo Robotics USB Hub", quantity: 1 },
      { itemId:"3003", itemName:"Brick 2 x 2", quantity: 2 } ];
      
});
```

Ce contrôleur pour le moment se contente d'initialiser la variable brickList utilisé dans l'itération. Le $scope est passé par injection de dépendance au moment de l'initialisation du contrôleur.

A noter, il faut quand même indiquer les fichier à charger pour rendre la page HTML.

```html
  </table>
  <script src="bower_components/angular/angular.js"></script>
  <script src="bower_components/angular-route/angular-route.js"></script>
  <script src="app.js"></script>
  <script src="controllers.js"></script>
</body>
</html>
```


## La vue HTML complète

```
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Brick Inventory</title>
</head>

<body ng-app="BrickInventoryApp" ng-controller="bricksController" >

  <table>
    <thead>
        <tr>
          <th></th>
          <th>Name</th>
          <th>Quantity</th>
        </tr>
    </thead>
    <tbody>
      <tr ng-repeat="brick in bricksList">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.quantity}} </td>
      </tr>
    </tbody>
  </table>

  <script src="bower_components/angular/angular.js"></script>
  <script src="bower_components/angular-route/angular-route.js"></script>
  <script src="app.js"></script>
  <script src="controllers.js"></script>
</body>
</html>
```

## Et le résultat

[[images/app-j1-v1.png]]

Bon c'est vrai c'est assez moche sans le CSS. Mais avec un peu de CSS ça rendra un peu mieux.

## Le même en plus joli

Les images proviennent du site [BrickLink](http://www.bricklink.com/catalogItemInv.asp?S=9580-1). C'est aussi sur ce site que la description du set a été téléchargée. Les images sont ajoutées dans le dossier images et l'arborescence ressemble maintenant à ce qui suit. 

[[images/dir-structure-j1-v1.png]]

Pour améliorer l'apparence une feuille de style est ajoutée, ainsi qu'un header en haut de page et la bonne classe sur la table.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Brick Inventory</title>
    <link href="http://netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css" rel="stylesheet">
</head>

<body ng-app="BrickInventoryApp" ng-controller="bricksController" >
    <div class="panel panel-default">
        <div class="panel-heading">Brick Inventory</div>
 
  <table class="table">
```

Le résultat est un peu plus propre.

[[images/app-j1-v1-with-CSS.png]]

A noter, il faut redémarrer le serveur quand on change le code Javascript (Ctrl-C puis relancer) mais les changements du code HTML peuvent se faire à chaud avec un simple rechargement de la page.

[Page Suivante](https://github.com/cfalguiere/BrickInventory/wiki/Le-Making-Of-%235)