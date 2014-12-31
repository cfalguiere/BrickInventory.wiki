# Jour 1, les modules

Les exemples que j'ai utilisent des modules. Les modules définissent des espaces de nommage. Même si ça n'est pas obligatoire et que l'application n'a pas beaucoup de code, ça reste une bonne pratique sur la durée. 


Dans l'exemple donné les modules sont organisé par type de composant (controlleur, services, ...). Je ne suis pas sûre de conserver ce découpage technique sur la durée car je préfère les organisations fonctionnelles, mais ça fourni une raison de faire plusieurs modules et de voir ce qu'implique les modules.

Pour l'instant l'application n'a que deux modules
- un module pour l'application
- et un module qui contient les controlleurs. 

L'application  BrickInventoryApp est définie dans le fichier app.js qui est le point d'entrée pour Angular et elle doit lister les modules qui sont lui sont attachés. 

&nbsp;

Le module des contrôleurs s'appelle 'BrickInventoryApp.controllers'. C'est la règle de nommage donnée par la plupart des exemples, le nom de l'application suivi d'un sous module.


Le module est créé en utilisant la primitive *'module'* d'Angular comme ci-dessous :


```javascript
// controllers.js
angular.module('BrickInventoryApp.controllers', [])
  .controller('bricksController', function($scope) {
    
    // initialisation du contrôleur
    ...       
});
```

Le module contient des composants que l'on ajout par une fonction qui dépend du type de module, ici *'controller'*. On lui passe le nom sous lequel le contrôleur est déclaré et la fonction qui le crée. Le nom permettra de référencer le contrôleur depuis le reste du code, par exemple dans la vue. 

&nbsp;


L'application  BrickInventoryApp est définie dans le fichier app.js qui est le point d'entrée pour Angular et elle doit lister les modules qui sont lui sont attachés. 

Les modules doivent aussi être ajouté 

```javascript
// app.js
'use strict';
angular.module('BrickInventoryApp', [
  'BrickInventoryApp.controllers'
]);
```
On déclare simplement le module par la fonction *'module'* en passant la liste des sous-modules.

&nbsp;

Ce code est dans différents fichiers. Il n'y a pas de contrainte formelle (comme les noms de classe en Java) mais on s'attend à ce que l'organisation des fichiers corresponde plus ou moins aux noms de fichier.

A noter, il faut indiquer les fichiers à charger en ressource de la page HTML.


```html
<!-- index.html -->
...
  </table>
  <script src="bower_components/angular/angular.js"></script>
  <script src="bower_components/angular-route/angular-route.js"></script>
  <script src="app.js"></script>
  <script src="controllers.js"></script>
</body>
</html>
```

&nbsp;

Voilà pour la structure, passons à la création de notre table de briques.

[[Lire la suite|LeMakingOf J1#13 Aligner les briques]]
