# Jour2, les tests unitaires, le retour


Bon, après revue, c'est assez logique, les tests ne sont pas dans la liste des fichiers. On ajoute les tests de test/unit/ et mes fichiers app.js, controllers.js et factories.js de app/

Le fichier de configuration de Karma fourni par angular-seed suit la convention qui est que les fichiers soient à côté des sources avec l'extension ..._test.js, et donc app/*.js suffit à la trouver.

Je n'aime pas cette pratique pour plusiers raison. Il faudra filtrer les .js au moment du déploiement. Mais surtout ça rend les cas de tests très adhérents à la structure du code alors qu'ils sont censés décrire des features.

J'ai crée un répertoire

```javascript
// karma.conf.js
...
    files : [
      'test/unit/*.js',
      'app/bower_components/angular/angular.js',
      'app/bower_components/angular-route/angular-route.js',
      'app/bower_components/angular-mocks/angular-mocks.js',
      'app/components/**/*.js',
      'app/*.js'
    ],
...
```
Allez dis, ils sont pas beaux mes fichiers de test ? 

ça ne change rien, preuve à l'appui. Il a l'air d'attendre quelque chose.

[[images/test-without-browser.png]]

&nbsp;

En fait il **faut** un browser. Soit, je peux comprendre que le moteur Javascript soit géré par un browser.

C'est juste que ça ne m'arrange pas. Je n'ai pas de couche graphique sur la VM. Ces VMs sont en principe destinées à être serveur et n'installent pas tous les services d'un poste de travail. Je pourrai la lancer en GUI si besoin, même si ça ne m'arrange pas trop.

Installons donc un browser.

Je n'ai pas trouvé le package Chrome, mais Firefox est disponible en package. 

```bash
sudo apt-get -y install firefox
```

Contre toute attente Firefox s'installe. Une retouche à la configuration et go ...

```javascript
// karma.conf.js
...
    browsers : ['Firefox'],

    plugins : [
            'karma-firefox-launcher',
            'karma-jasmine',
            'karma-junit-reporter'
            ], 
...
```

Suspense !

[[Lire la suite|LeMakingOf J2#07 Retour du retour des tests unitaires]]