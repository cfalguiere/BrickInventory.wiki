# Jour 2, le contrôleur

Il reste un dernier point, l'intégration de la liste des formes calculées par le service. 

Un test est ajouté sur le contrôleur pour vérifier la bonne intégration entre les deux composants. 

```javascript
describe('bricksController test', function(){

        beforeEach(module('BrickInventoryApp'));

        it('should create shapeList with 3 shapes', inject(function($controller) {
          var scope = {}
          var ctrl = $controller('bricksController', {$scope:scope});

          expect(scope.shapesList.length).toBe(3);
        }))
...
```

&nbsp;

Le code du contrôleur est modifié pour intégrer l'appel au service

```javascript
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope, bricksFactory, shapesService) {
    
    $scope.bricksList = bricksFactory
    
    $scope.shapesList = shapesService.selectShapes($scope.bricksList);
...
```
Notez que shapeService est injecté dans le contrôleur grâce à la déclaration sur la deuxième ligne

&nbsp;

La prochaine étape est de faire à peu près la même chose pour la gestion des couleurs. 

[[Lire la suite|LeMakingOf J2#15 Les couleurs]]
