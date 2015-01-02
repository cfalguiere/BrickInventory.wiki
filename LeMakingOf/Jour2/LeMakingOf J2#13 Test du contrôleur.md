# Jour 2, amélioration du test

Le test était un peu approximatif. Il y a plusieurs cas de figure

- le filtre peut être non sélectionné o sélectionné
- le test prennait juste 2 élements au lieu de vérifier l'ensemble

&nbsp;

L'imbrication des *describe* permet de bien organiser les spécifications 

- niveau 1 : je suis dans la vue
- niveau 2 : je reponse à une action sur un contrôle en particulier
- niveau 3 3 it : les différents cas de figure

Notez aussi qu'ils permettent de factoriser les initialisations de l'environnement.

```javascript
describe('bricksController test', function(){

    beforeEach(module('BrickInventoryApp'));

    describe('when shapeFilter is used ', function(){
        it('should ...', inject(function() {
    	// test du sélecteur de forme       
        }))
    })

    describe('when colorFilter is used ', function(){
        it('should ...', inject(function() {
    	// test du sélecteur de forme       
        }))
    })
})

Notez aussi qu'ils permettent de factoriser les initialisations de l'environnement dans les beforeEach

- pour les variables injectées 
- mais aussi pour des variables normales

```javascript
describe('bricksController test', function(){

    beforeEach(module('BrickInventoryApp'));

    describe('when shapeFilter is used ', function(){
        var scope 
        var ctrl 
        var bricksList

        beforeEach( inject(function($controller)  {
          scope = {}
          ctrl = $controller('bricksController', {$scope:scope});
          bricksList = scope.bricksList;
        }))
 
        it('should set all shapeFilters to true if unselected', function() {
          scope.filterByShape("Brick");
          scope.filterByShape(null);

          var matches = bricksList.filter( function (element) { return element.shapeFilter == true } )

          expect( matches.length ).toEqual( bricksList.length );
        })
        
        it('should set shapeFilter to true for Brick and false for other shapes', inject(function($controller) {
          scope.filterByShape("Brick");

          var hidden = bricksList.filter( function (element) { return element.shapeFilter == false } )
          var matches = bricksList.filter( function (element) { return element.shapeFilter == true } )
          expect(matches.length).toBe( 2 );
          expect(hidden.length).toBe( 10 );
          expect(bricksList[4].shapeFilter).toBe( true );
          expect(bricksList[5].shapeFilter).toBe( true );
        }))
    })
    ...
```

&nsp;


Il manque juste un point : le mock de la factory qui initialise les briques. A ce point à chaque fois que je rajoute des briques dans la factoy, je dois modifier le test.

ça peut être fait de manière très simple en remplaçant la valeur positionnée dans la scope par le contrôleur lorsqu'il appelle la facory.

```javascript
        beforeEach( inject(function($controller)  {
          scope = {}
          ctrl = $controller('bricksController', {$scope:scope});
          scope.bricksList = [ { groupName:"Brick", shapeFilter:false }, 
                               { groupName:"Robotics", shapeFilter:false },
                               { groupName:"Gear", shapeFilter:false }, 
                               { groupName:"Brick", shapeFilter:false },
                               { groupName:"Axle", shapeFilter:false } 
                             ]
          bricksList = scope.bricksList
        }))
		...
        it('should set shapeFilter to true for Brick and false for other shapes', inject(function($controller) {
          scope.filterByShape("Brick");

          var hidden = bricksList.filter( function (element) { return element.shapeFilter == false } )
          var matches = bricksList.filter( function (element) { return element.shapeFilter == true } )
          expect(matches.length).toBe( 2 );
          expect(hidden.length).toBe( 3 );
          expect(bricksList[0].shapeFilter).toBe( true );
          expect(bricksList[3].shapeFilter).toBe( true );
        }))
```

&nbsp;

Enfin j'ai isolé les tests qui sont juste de l'intégration. Il n'y a pas de règle métier là dedans. Juste un sanity check.


```javascript
describe('bricksController integration test', function(){
    var scope 
    var ctrl 
    var bricksList

    beforeEach(module('BrickInventoryApp'));

    beforeEach( inject(function($controller)  {
      scope = {}
      ctrl = $controller('bricksController', {$scope:scope});
      bricksList = scope.bricksList;
    }))

    describe('bricksController and bricksFactory', function(){

        it('should create brickList with some bricks', function() {
          expect(scope.bricksList).toBeDefined();
          expect(scope.bricksList.length).toBeGreaterThan(1);
        })

    });

    describe('bricksController and shapesService', function(){

        it('should create shapeList with some shapes', function() {
          expect(scope.shapesList).toBeDefined();
          expect(scope.shapesList.length).toBeGreaterThan(1);
        }))

    });
    ...
```


[[Lire la suite|LeMakingOf J2#14 Premier service]]
