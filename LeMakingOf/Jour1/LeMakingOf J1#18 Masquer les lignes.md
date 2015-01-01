# Jour 1, masquer les lignes complétées

Pour terminer la sélection des briques, il faut cacher les briques qui ne sont plus utiles. Ce sont les briques pour lesquelles le compte est égal à la quantité.

Ce calcul ne peux pas être fait dans la vue parce qu'elle peut être réaffichée plusieurs fois. On va ajouter un indicateur dans le modèle qui sera mis à jour lorsque l'on incrémente le compteur et qui permettra de décider d'afficher ou pas la ligne dans la vue.

La structure de données brique a maintenant un attribut *show* qui portera cette information/

&nbsp;

Dans un composant itératif, une ligne peut être facilement masquée en utilisant *ng-show*. Cette directive est basée sur l'attribut *show* de la brique.

```html
    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="brick.show">
```
&nbsp;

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

&nbsp;

Après un redémarrage, si on reclique sur la brique rouge qui est en 2 exemplaires, elle disparaît de la liste.

[[images/app-j1-v2-hidden-brick.png]]

&nbsp;

Fin de la première journée, c'est l'heure du bilan.

[[Lire la suite|LeMakingOf J1#19 Le bilan]]
