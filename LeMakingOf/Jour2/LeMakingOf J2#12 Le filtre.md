# Jour 2, le filtre

Et pour finir le filtre sur la forme.

Le filtre se présente comme une liste déroulante. Dans un premier temps, je mettrai en dur la list des options dans le contrôleur.

&nbsp;

On va rajouter une barre de boutons en haut de la page. La balise HTML pour les listes déroulantes est 'select' et AngularJS ajoute des attributes ng-model, ng-options, ng-click, pour configurer cette liste.

- ng-model indique quel attribut du modèle est mappé, c'est à dire sert à définir la ligne sélectionnée et alimentée lorsque l'utilisateur sélectionne une valeur
- ng-options est l'itérateur qui alimente la liste d'options. La syntaxe utilisée indique que l'on veut les valeurs de la liste shapesList telles qu'elles sont dans la liste. Cette liste contient des chaînes.
- ng-click indique le callback qui sera appellé lorsque l'utiliseur fait son choix

```html
<!-- index.html -->
...
            <div class="panel-heading">Brick Inventory</div>
            <div class="panel-body">
              <form>
                   &nbsp;
                   Filters: 
                   &nbsp;
                   <select ng-model="selectedShape" ng-options="shape for shape in shapesList"
                           ng-click="filterByShape(selectedShape)">
                      <option value="">-- choose shape --</>    
                   </select>
                </form>
            </div>
...
```

&nbsp;

Il faut rajouter les éléments que la vue attend dans le contrôleur 
- selectedShape
- shapesList
- filterByShape


La fonction de filtrage est un peu compliquée, donc c'est un bon endroit pour tester. 

```javascript
describe('bricksController test', function(){

    beforeEach(module('BrickInventoryApp'));

    it('should set shapeFilter to true for each Brick and false for other shapes', inject(function($controller) {
          var scope = {}
          var ctrl = $controller('bricksController', {$scope:scope});
          var bricksList = scope.bricksList;
          scope.filterByShape("Brick");

          expect(bricksList[0].shapeFilter).toBe( false);
          expect(bricksList[4].shapeFilter).toBe( true);
    }))

});
```

Notez que le pattern n'est pas tout à fait le même que pour le test de la factory. 

On injecte l'application dans *beforeEach*. 
Et dans *it* on n'injecte pas une instance du contrôleur mais la fonction $controller qui permettra de retrouver de créer un nouveau controlleur. Le scope est crée dans le test et peut donc être alimenté.
Il n'est pas nécessaire de créer la factory et les services ils seront crées par l'injection de dépendance. C'est magique, et bien pratique.

&nbsp;

Et l'ajout des attributs et de la fonction dans le code du contrôleur :

```javascript
// bricksConroller    
...
    $scope.shapesList =  [ "Brick", "Robotics" ];
    $scope.selectedShape = null; 

    $scope.filterByShape = function(selectedShape) {
      if (selectedShape == null) {
        angular.forEach($scope.bricksList, function(brick) { 
          brick.shapeFilter = true;
        } )
      } else {
        angular.forEach($scope.bricksList, function(brick) { 
          brick.shapeFilter = (brick.groupName == selectedShape);
        } )
      }
    };
```

Que noter :

- les élements du modèle accessibles depuis la vue sont ajouté à $scope
- la même technique est utilisée que pour show mais cette fois avec shapeFilter
- il y a plusieurs manières de faire une boucle avec AngularJS. angular.forEach est la variante Angular. Pour chaque élement de bricksList, la foncton déclarée est appelée. ça n'est pas forcément très efficace par rapport à une boucle for mais c'est idiomatique

&nbsp;

Il faut ajouter l'attribut *shapeFilter* sur la brique dans la factory et l'initialiser à true.

```javascript
// bricksFactory
    function buildBrick(id, name, qty, colorId, groupName) {
       return { 
        itemId: id,
        itemName: name,
        quantity: qty,
        colorId: colorId,
        groupName: groupName,
 	count: 0,
        shapeFilter: true,
	show: true 
      };
    }
```

Dans la table, il y a maintenant une double condition à l'affichage : show et shapeFilter doivent être à true pour que la ligne soit affichée.

```html
    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="(brick.show && brick.shapeFilter)">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.groupName}}</td>
        <td>{{brick.count}}/{{brick.quantity}} </td>
	    <td><button class="btn btn-default" ng-click="found(brick)">Found</button></td>
      </tr>
    </tbody>
```

&nbsp;

Et voilà 

[[images/app-j2-v3.png]]

&nbsp;

[[Lire la suite|LeMakingOf J2#13 Test du contrôleur]]


