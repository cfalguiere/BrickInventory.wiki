# Jour 1, aligner les briques

Faire des tableaux c'est souvent un peu laborieux. Et là j'ai eu une vrai bonne surprise. Tout ça a marché en 2 mn.

&nbsp;

Si vous souhaitez plus d'informations sur le templating vous pouvez commencer par la description faite dans [le tutorial angular JS](https://docs.angularjs.org/tutorial/step_02). Je vais seulement présenter ce qui m'est nécessaire.

Angular fourni des directives qui permettent de composer facilement un tableau. 

*ng-repeat* permet de déclarer un itérateur utilisé sur chaque ligne lorsque l'on utilise *brick*. Ici l'itérateur fourni chaque élément de la liste 'bricksList' sous le nom brick.

```html
  <table>
    <tbody>
      <tr ng-repeat="brick in bricksList">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.quantity}} </td>
      </tr>
    </tbody>
  </table>
```

La notation {{ }} permet de substituer la valeur de la variable et on pourra insérer facilement un des attributes de 'brick' dans chaque colonne.


&nbsp;


Les valeurs bricksList et ses éléments doivent se trovuer dans le scope du contrôleur. 

La vue est associée à une application et un contrôleur dans le body par 'ng-app' et 'ng-controller'.


```html
<body ng-app="BrickInventoryApp" ng-controller="bricksController" >
 <table class="table">
      <tr ng-repeat="brick in bricksList">
        <td><img src="img/bricks/{{brick.itemId}}.gif" /></td>
        <td>{{brick.itemName}}</td>
        <td>{{brick.quantity}} </td>
      </tr>
    </tbody>
  </table>
```


C'est ce qui va permettre de retrouver la variable *bricksList*  dans le modèle sous le scope du contrôleur et de gérer les interactions avec le contrôleur plus tard.

Vous pouvez voir comment les composant sont bindés dans le schéma ci-dessous.

[[images/design-v1.png]]

Le données de la vue et du modèle sont liées dans les deux sens. Si la valeur du modèle change, la valeur est modifiée dans la vue. Si la vue est éditable, la valeur sera mise à jour dans le modèle.

&nbsp;

Maintenant qu'on a la vue, passons à notre contrôleur.

[[Lire la suite|LeMakingOf J1#14 Le controller]]