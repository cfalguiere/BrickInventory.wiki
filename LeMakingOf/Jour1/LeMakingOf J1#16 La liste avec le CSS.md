## Jour1, Le même en plus joli

Rien qu'un peu de CSS va bien améliorer les choses.

Une feuille de style bootstrap est ajoutée, ainsi qu'un header en haut de page et la bonne classe sur la table.

```html
<!DOCTYPE html>
<html>
<head>
    <title>Brick Inventory</title>
    <link href="http://netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.min.css" rel="stylesheet">
</head>

<body ng-app="BrickInventoryApp" ng-controller="bricksController" >
    <div class="panel panel-default">
        <div class="panel-heading">Brick Inventory</div>
 
  <table class="table">
```

&nbsp;

Les images des briques proviennent du site [BrickLink](http://www.bricklink.com/catalogItemInv.asp?S=9580-1). C'est aussi sur ce site que la description du set a été téléchargée.

Les images sont ajoutées dans le dossier 'app/images' et l'arborescence ressemble maintenant à ce qui suit. 

[[images/dir-structure-j1-v1.png]]

&nbsp;

Le résultat est un plus pro, en tout cas c'est un bon début.

[[images/app-j1-v1-with-CSS.png]]

&nbsp;

Je n'ai pas parlé jusqu'à présent de la façon de faire le rendu. 

Les changements du code HTML peuvent se faire à chaud avec un simple rechargement de la page dans le navigateur.

En revanche, il faut redémarrer le serveur quand on change le code Javascript (Ctrl-C puis relancer) mais c'est rapide.

&nbsp;

Maintenant qu'on a une liste, on peut passer à la feature numéro 2 permettre de séleection un élement dans la liste pour incrémenter le compteur.

[[Lire la suite|LeMakingOf J1#17 Premier callback]]