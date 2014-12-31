# Jour 1, la liste de briques

Après tous ces efforts, on aura bien mérité notre liste de briques.

Si vous souhaitez copier le code, voici la vue  HTML complète 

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

Et voilà le résultat.

[[images/app-j1-v1.png]]

Bon c'est vrai c'est assez moche sans le CSS et sans les images. Chaque chose en son temps.

[[Lire la suite|LeMakingOf J1#16 La liste avec le CSS]]
