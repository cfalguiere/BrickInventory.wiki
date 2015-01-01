# Jour2, la mise à jour de la table


Ayant du'itliser le service dans l contrôeru, on va modifier les données et l'affichage pour voir la valeur de la forme.

La table doit maintenant avoir une colonne supplémentaire pour afficher la forme :

```html
    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="brick.show">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.groupName}}</td>
        <td>{{brick.count}}/{{brick.quantity}} </td>
	<td><button class="btn btn-default" ng-click="found(brick)">Found</button></td>
      </tr>
    </tbody>
```

&nbsp;

Et il faut pour ça que la liste soit initialisée avec un attribut 'groupName' dans la factory :

```javascript
angular.module('BrickInventoryApp.factories', [])
  .factory('bricksFactory', function() {
...            
    function buildBrick(id, name, qty, colorId, groupName) {
       return { 
        itemId: id,
        itemName: name,
        quantity: qty,
        colorId: colorId,
        groupName: groupName,
 	      count: 0,
	      show: true 
      };
    }
    
    brickList.push(buildBrick("9581-1", "WeDo Robotics USB Hub", 1, 0, "Robotics"));
...
```

&nbsp;

On a maintenant une nouvelle colonne affichant la forme de la brique.

[[images/app-j2-v2.png]]

&nbsp;

[[Lire la suite|LeMakingOf J2#12 Le filtre]]

