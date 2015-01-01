# Jour2, les tests unitaires 

Quel est le problème avec les test unitaires ?

Le socle vient avec un exemple de test dans e2e-tests qui utilise [Jasmine](http://jasmine.github.io/) dans e2e-tests/scenario.js, [Protractor](http://angular.github.io/protractor/#/) un outil de test d'IHM équivalent à Selenium  et une configuration pour [Karma](http://karma-runner.github.io/0.12/index.html) qui est un test runner.

Lancons ça pour voir. 

La suite de test se lance avec *'npm test'*.

Cette commande est définie dans le fichier *package.json* fourni par angular-seed et fait "karma start karma.conf.js". 

[[images/karma-fail.png]]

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


[[Lire la suite|LeMakingOf J2#06 Retour des tests unitaires]]