# Jour 1, le controller

Le contrôleur est le composant auquel est délégué la gestion des actions comme traiter un bouton de formulaire ou les actions à faire sur des clicks.

&nbsp;

Pour le moment, le contrôleur gèrera la liste de briques. ça n'est pas pas son rôle normalement.

Ce sera un point à revoir, mais pour l'instant je croise des exemples de service, de factories, de provider et tout cas n'est pas très clair. En plus, les implémentations ne sont pas directement réutilisables car je n'ai pas de service REST.

&nbsp;

Le code complet du controlleur est ci-dessous.

```javascript
// controller.js
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
    
    $scope.bricksList = [ 
      { itemId:"9581-1", itemName:"WeDo Robotics USB Hub", quantity: 1 },
      { itemId:"3003", itemName:"Brick 2 x 2", quantity: 2 } ];
      
});
```

Il se contente d'initialiser la variable *'bricksList'* utilisée dans lav vue. Plus tard, on lui ajoutera des opérations comme la prise en charge de la sélection d'une brique ou des filtres.

La variable $scope qui représente le modèle est passée par injection de dépendance au moment de l'initialisation du contrôleur. C'est pour ça que la fonction qui créer le contrôleur prend $scope en paramètre 

```javascript
function($scope) { ... }
```

&nbsp;

Tout est prêt pour le montage.

[[Lire la suite|LeMakingOf J1#15 La liste de briques]]


