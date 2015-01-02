# Jour 2, Les couleurs

Le principe de la gestion des couleurs est assez voisin de celui des formes. Les difficultées sont causées par le mapping entre les codes couleurs que j'ai dans le référentiel, et les noms de couleur que j'affiche pour l'utilisateur.

Un colorFilter et colorName est ajouté sur la brique. L'indicateur de visibilité porte maintenant sur 3 attributs. Je ne rentre pas en détail, c'est le même principe de gestion ue la forme.

```html
<!-- index;html -->
    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="(brick.show && brick.colorFilter && brick.shapeFilter)">
...
            <td>{{brick.colorName}}</td>
            <td>{{brick.itemName}}</td>
```    

&nbsp;

Une autre liste déroulante est ajoutée dans la vue.

```
<!-- index;html -->
                   <select ng-model="selectedColor" ng-options="color.name for color in colorsList"
                           ng-click="filterByColor(selectedColor)">
                       <option value="">-- choose color --</>    
                   </select>
```

&nbsp;

Le contrôleur à une modification similaire à celle des formes.

```javascript
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope, bricksFactory, colorsService, shapesService) {
...
    $scope.colorsList = colorsService.selectColors($scope.bricksList);
    $scope.selectedColor = null; 
...
    $scope.filterByColor = function(selectedColor) {
      if (selectedColor == null) {
        angular.forEach($scope.bricksList, function(brick) { 
          brick.colorFilter = true;
        } )
      } else {
        angular.forEach($scope.bricksList, function(brick) { 
          brick.colorFilter = (brick.colorId == selectedColor.id);
        } )
      }
    };
...
```

Pensez à injecter *colorsService*

&nbsp;

La factory va ajouter un attribut colorName à la brique. Elle utilise *colorsService* pour déterminer le nom de la couleur.

```javascript
angular.module('BrickInventoryApp.factories', [])
  .factory("bricksFactory", function(colorsService) {

    var brickList = [];
    
    function buildBrick(typ, id, name, qty, colorId, groupName) {
       var colorName = colorsService.getColorName(colorId);
...
```

Pensez à injecter *colorsService* dans la factory et aussi dans sont test.

```javascript
    describe('when I call factory', function(){
        beforeEach(module('BrickInventoryApp.services'));
        beforeEach(module('BrickInventoryApp.factories'));
        it('returns a list of 6 bricks with colorNames', inject(function(bricksFactory){

           expect( bricksFactory[4].colorName ).toEqual( "Red" ) ;

        }))
    })
```

&nbsp;

Le service dédié aux couleurs est ajouté dans le module *BrickInventoryApp.services*. Comme on a maintenant 2 services dans le même module, on ne peut pas créer le module à chaque fois. Sur le deuxième service module n'a qu'un paramètre et c'est un finder cette fois, il ne crée pas le module.

```javascript
angular.module('BrickInventoryApp.services', [])
  .service("shapesService", function() {
...
});

angular.module('BrickInventoryApp.services')
  .service("colorsService", function() {
     ...
});
```

Comme c'est un builder, les ajouts de composants peuvent s'enchaîenr. On peut aussi écrire ça

```javascript
angular.module('BrickInventoryApp.services', [])
  .service("shapesService", function() {
...
})

  .service("colorsService", function() {
     ...
});
```



&nbsp;

La sélection des couleurs à afficher dans la liste se fait selon le même principe que pour les formes. Le service colorsService extrait la liste des couleurs de la liste des briques.

```javascript
    describe('when I call selectColors', function(){
        beforeEach(module('BrickInventoryApp.services'));
        it('returns a list of color tuples', inject(function(colorsService){ 
          
          var brickList = [ { colorId: 5 }, { colorId: 0 } ];
                                             
          expect( colorsService.selectColors(brickList) ).toEqual( [ { name: "Red", id:5}, { name: "Undefined", id:0 } ]) ;

        }))
    })
```

Et l'implémentation est identique à celle de la forme. 

&nbsp;

D'autres opérations utilitaires sont ajoutées pour la conversion des codes et des noms. 

```
// colorsService
     var colors = [
       {name:'Red', id:5},
       {name:'Brown', id:88},
       {name:'Undefined', id:0}
     ];

    this.getColorName = function(id) {
      function match(anId) {
        return anId == id;
      }
      return colors
              .filter( function (element) { return match(element.id); } )
              .map( function (element) {return element.name;} )[0];
    }
```

&nbsp;

Voilà le résultat, avec la gestion des couleurs et des resets (dont je ne parlerai pas pare qu'il n'y a pas grand chose à dire).

[[images/app-final.png]]

&nbsp;

C'est l'heure du bilan jour 2.

[[Lire la suite|LeMakingOf J2#17 Le bilan]]

