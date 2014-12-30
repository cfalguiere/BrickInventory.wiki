
# Jour2, les tests unitaires 

Quel est le problème avec les test unitaires ?

Le socle vient avec un exemple de test dans e2e-tests qui utilise [Jasmine](http://jasmine.github.io/) dans e2e-tests/scenario.js, [Protractor](http://angular.github.io/protractor/#/) un outil de test d'IHM équivalent à Selenium  et une configuration pour [Karma](http://karma-runner.github.io/0.12/index.html) qui est un test runner.

Lancons ça pour voir. La suite de test se lance avec *'npm test'*.

[[images/j2/karma-fail.png]]

Bon OK, ça plante parce qu'il ne trouve pas Chrome. La configuration Karma suppose que l'on va faire des tests d'IHM et s'appuie sur Chrome. Pour l'instant je n'en ai pas besoin. Pourquoi pas l'enlever ?

```javascript
// karma.conf.js
module.exports = function(config){
  config.set({

    basePath : './',

    files : [
      'app/bower_components/angular/angular.js',
      'app/bower_components/angular-route/angular-route.js',
      'app/bower_components/angular-mocks/angular-mocks.js',
      'app/components/**/*.js',
      'app/view*/**/*.js'
    ],

    autoWatch : true,

    frameworks: ['jasmine'],

    //browsers : ['Chrome'],

    plugins : [
            //'karma-chrome-launcher',
            //'karma-firefox-launcher',
            'karma-jasmine',
            'karma-junit-reporter'
            ],

    junitReporter : {
      outputFile: 'test_out/unit.xml',
      suite: 'unit'
    }

  });
};
```

Tout marche bien mais ça ne fait aucun test. Bon, après revue, c'est assez logique, les tests ne sont pas dans la liste des fichiers, les tests dans test/unit et mes fichiers app.js, controllers.js et factories.js.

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
Au passage j'ai noté un truc amusant. 

[[images/j2/node-constant-warn.png]]

Quelle que soit l'erreur (ici une virgule oubliée dans le fichier de config) le même warning est affiché. Souvenez vous, celui du début qui indique que la commande 'node' est utilisée. En fait j'ai eu de la chance au début que le message soit pertinent dans ce cas là, vu que dans 99% des cas il ne l'est pas. Je suppose qu'à la longue on ne voit plus ce genre de chose, mais au début c'est déroutant.

Est ce que rajouter les fichiers de test change quelque chose ? Non.

En fait il faut un browser. Soit, je peux comprendre que le moteur Javascript soit dans un browser.

C'est juste que ça ne m'arrange pas. Je n'ai pas de couche graphique sur la VM. Ces VM sont en principe destinées à être serveur et n'installent pas tous les services d'un poste de travaiL. Je pourrai la lancer en GUI si besoin, même si ça ne m'arrange pas trop.

Je n'ai pas trouvé le package Chrome, mais Firefox est disponible en package. 

```bash
sudo apt-get -y install firefox
```

Contre tout attente Firefox s'installe. Une retouche à la configuration et go ...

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

Pas de panique ! C'était plus ou moins prévisible. Lancer firefox headless nécessite une configuration particulière. Le plan B ne marche pas, passons au plan C, PlantomJS.

```javscript
...
// karma.conf.js
    browsers : ['PhantomJS'],

    plugins : [
            'karma-phantomjs-launcher',
            'karma-jasmine',
            'karma-junit-reporter'
            ],
...
```

ça marche !!! 

[[images/j2/test-fail-module-not-found.png]

Si, si, le test échoue, ça veut dire que le test a été lancé !!!

Bizarrement, je n'ai rien installé pour utiliser PhantomJS, il a l'air de venir avec Firefox. 

Et au fait le code test ? Hmmm, ça peut attendre.

Allez, 2 barres de chocolat, une mug de thé pour tenir le coup, et normalement on devrait avoir un test avant ce soir.

