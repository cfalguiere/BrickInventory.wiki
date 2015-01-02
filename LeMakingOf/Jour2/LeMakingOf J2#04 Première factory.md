# Jour2, Première factory

Comme à chaque ajout de contrôleur et de service j'ai 3 étapes à faire 


- créer le composant et l'ajouter au module
- ajouter le module à l'application si c'est un nouveau module
- ajouter le fichier dans les ressouces de la page


La factory suit le même plan qur le contrôleur: 

```javascript
angular.module('BrickInventoryApp.factories', [])
  .factory('bricksFactory', function() {

    var brickList = [];
    
    ...
    
    return brickList;
});
```
Elle est crée dans un module *BrickInventoryApp.factories* et par la nction *factory*. 

Notez que la factory retourne une instance. Ce n'est pas le cas pour le controleur et le service.

&nbsp;

Il faut ajouter le module de la factory à l'application 

```javascript
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers',
  'BrickInventoryApp.factories'
]);
```

et le fichier supplémentaire dans les ressources de la page 

```html
  <script src="app.js"></script>
  <script src="controllers.js"></script>
  <script src="factories.js"></script>
</body>
</html>
```

&nbsp;

Je n'ai pas encore décidé d'un plan de nommage et je suis les exemples. J'ai décidé de faire au plus simple et la factory est dans son module et un fichier factories.js dans la racine. D'une manière générale, je préfère les organisations fonctionnelles et je reverrai ça plus tard.

&nbsp;

Voyons maintenant ce que contient la factory. 

La fonction initialise une liste de brique et la retourne comme objet crée par la factory. 

```javascript
angular.module('BrickInventoryApp.factories', [])
  .factory('bricksFactory', function() {

    var brickList = [];
            
    function buildBrick(id, name, qty, colorId) {
       return { 
        itemId: id,
        itemName: name,
        quantity: qty,
        colorId: colorId,
        count: 0,
        show: true 
      };
    }
    
    brickList.push(buildBrick("9581-1", "WeDo Robotics USB Hub", 1, 0));
    brickList.push(buildBrick("9583-1", "WeDo Robotics Motion Sensor", 1, 0));
    brickList.push(buildBrick("9584-1", "WeDo Robotics Tilt Sensor",	1, 0));
    brickList.push(buildBrick("970c00", "Hips and Legs",	1, 88));
    brickList.push(buildBrick("3010", "Brick 1 x 4",	2, 5));
    brickList.push(buildBrick("3003", "Brick 2 x 2", 2, 5));
    
    return brickList;
});
```
Une fonction utilitaire *buildBrick* contruit chaque map. J'aurais pu faire un objet Brick, mais je ne suis pas très à l'aise avec Javascript et pour l'instant ça ne me sert pas vraiment, donc faisons simple.

&nsbsp;

On passe forcément pas une période ça : 

[[images/app-j1-v2-fail.png]]

Comme il n'y a pas beaucoup de code, on peut  par élimination trouver le point où le javascript a planté mais ça reste quand même un peu barbant. Prochaine étape, faire marcher les tests.

&nbsp;

Et finalement la même chose qu'avant ... mais c'était le but du refactoring.

[[images/app-j1-v2.png]]

&nbsp;

[[Lire la suite|LeMakingOf J2#05 Tests unitaires]]