# Jour 2, Le premier service


Il reste un dernier point, calculer la liste des formes à partir de la liste des briques. 

Pour le moment, le contrôleur founir une liste pré-déterminée. J'ai décidé de mettre la gestion des formes dans un service séparé. 

J'ai ajouté un nouveau module 'BrickInventoryApp.services' et un service 'shapesService'. Ce service n'a qu'une fonction  'selectShapes' qui construit une liste de nom de formes à partir de la liste des briques. Le nom de la forme se trouve dans l'attribut 'groupName' de la brique.

Le test du service n'est pas très différent du test de la factory. il appelle la fonction 'selectShapes' avec une liste de briques réduite à ce qui nous intéresse, le groupName et vérifie que les formes présentes ont bien été trouvées et dédoubblonnées.

```javascript
describe('shapesService test', function(){

    describe('when I call selectShapes', function(){
        beforeEach(module('BrickInventoryApp.services'));
        it('returns a list of shapes', inject(function(shapesService){ 
          
          var brickList = [ { groupName: "Brick" }, { groupName: "Brick" }, { groupName: "Minifigure" } ];
                                             
          expect( shapesService.selectShapes(brickList) ).toEqual( [ "Brick", "Minifigure"  ]) ;

        }))
    })

});
```

Le code du service est dans un fichier 'services.js' (mon plan de nommage est toujours un peu vague). 
Le service est dans un nouveau module.

```javascript
angular.module('BrickInventoryApp.services', [])
  .bricksServiceModule.service("shapesService", function() {

     function uniqueShapes(brickList) {
       var out = [];
       // for each brick, checks whether the shape is in out and add it if need be
       return out;
    }

    this.selectShapes = function(brickList) {
      return uniqueShapes(brickList);
    }

});
```
Notez que le service  ne retourne rien. 

Il instancie des fonctions qui pourront être utilisées plus tard par les utilisateurs du service, comme selectShapes. 

La syntaxe de selectShape est différente d'une fonction classique comme *uniqueShapes*. C'est un attribut du service qui contient une fonction.

Depuis l'extérieur on les invoque sur le service de manière assez classique
```
    $scope.shapesList = shapesService.selectShapes($scope.bricksList);
```

J'ai zappé le contenu de uniqueShapes qui n'a pas beaucoup d'importance ici. C'est juste pour montrer que l'on peut déclarer des fonctions dans le service. Elles sont accessibles dans le service, mais pas de l'extérieur pour les utilisateurs du service.

&nbsp;

L'application a un nouveau module et un nouveau fichier de ressources.
 
Donc notez qu'il faut ajouter le module dans l'application *BrickInventoryApp* 

```javascript
// app.js
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers',
  'BrickInventoryApp.factories',
  'BrickInventoryApp.services'
]);
```

et le fichier dans les ressources.

```html
  <script src="app.js"></script>
  <script src="controllers.js"></script>
  <script src="factories.js"></script>
  <script src="services.js"></script>
        </div>
    </div>
</body>
</html>
```

&nbsp;

Mon test doit passer maintenant. 


Et oui ! 

[[images/test-success-j2-v2.png]]

&nbsp;

Au passage, je n'ai pas compris pourquoi j'ai toujours 3 test en plus depuis le début. Si quelqu'un sait me dire, n'hésitez pas ...


[[Lire la suite|LeMakingOf J2#15 Intégration]]

