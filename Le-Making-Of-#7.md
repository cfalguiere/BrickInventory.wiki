
# Jour2, les tests unitaires 

Quel est le problème avec les test unitaires ?

Le socle vient avec un exemple de test dans e2e-tests qui utilise [Jasmine](http://jasmine.github.io/) dans e2e-tests/scenario.js, [Protractor](http://angular.github.io/protractor/#/) un outil de test d'IHM équivalent à Selenium  et une configuration pour [Karma](http://karma-runner.github.io/0.12/index.html) qui est un test runner.

Lancons ça pour voir. 

La suite de test se lance avec *'npm test'*.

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

Tout marche bien mais ça ne fait aucun test. 

Bon, après revue, c'est assez logique, les tests ne sont pas dans la liste des fichiers. On ajoute les tests de test/unit/ et mes fichiers app.js, controllers.js et factories.js de app/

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

Est ce ça change quelque chose ? 

Non, preuve à l'appui. Il a l'air d'attendre quelque chose.

[[images/j2/test-without-browser.png]]

En fait il faut un browser. Soit, je peux comprendre que le moteur Javascript soit dans un browser.

C'est juste que ça ne m'arrange pas. Je n'ai pas de couche graphique sur la VM. Ces VM sont en principe destinées à être serveur et n'installent pas tous les services d'un poste de travail. Je pourrai la lancer en GUI si besoin, même si ça ne m'arrange pas trop.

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

Allez s'il te plait je voudrait bien voir un test marcher d'ici ce soir ...

ça marche !!! 

[[images/j2/test-fail-module-not-found.png]]

Si, si, ça marche. Le test échoue, ça veut dire que le test a été lancé !!!

Bizarrement, je n'ai rien installé pour utiliser PhantomJS, il a l'air de venir avec Firefox. 
Les modules npm comme karma-phantomjs-launcher sont également téléchargés tout seuls par gestion des dépendances lors du lancement de 'npm test'.

## Et au fait le code test ? 

Hmmm, ça peut attendre.

Allez, 1 tartine, 2 barres de chocolat, un demi-litre de thé pour tenir le coup, et normalement on devrait avoir un test avant ce soir.

