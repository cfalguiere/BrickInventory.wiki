# Jour 2, Le test unitaire Reloaded

Vous vous rappelez, avant la pause goûter, le test est lancé mais échoue.

[[images/test-fail-module-not-found.png]]

&nbsp;

En fait l'ordre de déclaration des fichiers compte.

```javascript
// karma.conf.js
    files : [
      'test/unit/*.js',
      'app/bower_components/angular/angular.js',
      'app/bower_components/angular-route/angular-route.js',
      'app/bower_components/angular-mocks/angular-mocks.js',
      'app/components/**/*.js',
      'app/*.js'
    ],
```
Lorsque le fichier de test est avalué, app.js et les modules n'ont pas encore été chargés. Une fois, remis les déclarations dans le bon ordre, le test passe.

```javascript
// karma.conf.js
    files : [
      'app/bower_components/angular/angular.js',
      'app/bower_components/angular-route/angular-route.js',
      'app/bower_components/angular-mocks/angular-mocks.js',
      'app/components/**/*.js',
      'app/*.js',
      'test/unit/*.js'
    ],
```

[[images/test-success.png]]

&nbsp;

Au passage, en déplaçant les lignes un peu vite, j'ai noté un truc amusant. 

[[images/node-constant-warn.png]]

Quelle que soit l'erreur (ici une virgule mal placée dans le fichier de config) le même warning est affiché. Souvenez vous, celui du début qui indique que la commande 'node' est utilisée. En fait j'ai eu de la chance au début que le message soit pertinent dans ce cas là, vu que dans 99% des cas il ne l'est pas. Je suppose qu'à la longue on ne voit plus ce genre de chose, mais au début c'est déroutant.


[[Lire la suite|LeMakingOf J2#09 Test de la factory]]