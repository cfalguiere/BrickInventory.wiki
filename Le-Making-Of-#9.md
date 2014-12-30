# Jour2, Le premier service

Il me reste deux fonctions principales pour que l'outil soit utilisable

- afficher les noms des couleurs car les codes 5 ou 88 pour rouge et marron ne sont pas très parlants 
- pouvoir filtrer sur les couleurs ou les formes car pour l'exemple j'ai mis 6 briques mais il y en a 67 variantes dans le kit

J'ai commencé par la gestion des couleurs, mais j'ai du aborder 2 difficultés en même temps. Donc je vais commencer par expliquer la gestion des formes.

Les briques peuvent être classées en plusieurs catégories, les briques, les axes, les capteurs, les minifigures. C'est un premier tri intéressant. 

Je n'ai pas de liste pré-établie. Ce concept n'est pas présent dans les données que j'ai téléchargé. Pour le moment je rajoute cette information à la main. 

Je vais avoir besoin 
- d'une liste déroulante pour afficher la liste des valeurs 
- d'une fonction dans le contrôleur qui change la valeur courante du filtre
- d'une fonction utilitaire pour déterminer la liste des valeurs de forme à partir des données de la liste des briques

## Le service 

J'ai décidé de mettre cette fonction dans un service séparé. Les services comme les factories sont toujours des singletons.

J'ai ajouté un nouveau module 'BrickInventoryApp.services' et un service 'shapesService'. Ce service n'a qu'une fonction  'selectShapes' qui construit une liste de nom de formes à partir de la liste des briques. Le nom de la forme se trouve dans l'attribut 'groupName' de la brique.

Le test du service n'est pas très différent du test de la factory. il appelle la fonction 'selectShapes' avec une liste de briques réduite à ce qui nous intéresse. 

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

Le code du service est dans un fichier 'services.js' (toujours pas décidé d'un plan de nommage). 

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
L'execution de cette fonction ne retourne rien. Elle instancie des fonctions qui pourront être utilisées plus tard par les utilisateurs du service, comme selectShapes. Notez que la syntaxe est différente. selectShape est un attribut qui contient une fonction.

J'ai zappé le contenu de uniqueShapes qui n'a pas beaucoup d'importance ici. C'est juste pour montrer que l'on peut déclarer des fonctions dans le service. Elles sont accessibles dans le service, mais pas pour les utilisateurs du service.

L'application a un nouveau module et un nouveau fichier de ressources :

```javascript
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers',
  'BrickInventoryApp.factories',
  'BrickInventoryApp.factories'
]);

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

Mon test doit passer maintenant. Et oui ! 

## La mise à jour de la page

    <tbody>
      <tr ng-repeat="brick in bricksList" ng-show="brick.show">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.groupName}}</td>
        <td>{{brick.count}}/{{brick.quantity}} </td>
	    <td><button class="btn btn-default" ng-click="found(brick)">Found</button></td>
      </tr>
    </tbody>


[[images/j2/test-success-j2-v2.png]]

Au passage, je n'ai pas compris pourquoi j'ai toujours 3 test en plus depuis le début. Si quelqu'un sait me dire ...








---

bouton reset count

filtre sur les formes

gestion du nom des couleurs dans un service 

filtre sur les couleurs 
