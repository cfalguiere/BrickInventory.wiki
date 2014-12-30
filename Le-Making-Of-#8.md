Jour2, Le test unitaire Reloaded

Vous vous rappelez, le test est lancé mais échoue.

[[images/j2/test-fail-module-not-found.png]]

## Et le test passa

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

[[images/j2/test-success.png]]

Au passage, en déplaçant les lignes un peu vite, j'ai noté un truc amusant. 

[[images/j2/node-constant-warn.png]]

Quelle que soit l'erreur (ici une virgule mal placée dans le fichier de config) le même warning est affiché. Souvenez vous, celui du début qui indique que la commande 'node' est utilisée. En fait j'ai eu de la chance au début que le message soit pertinent dans ce cas là, vu que dans 99% des cas il ne l'est pas. Je suppose qu'à la longue on ne voit plus ce genre de chose, mais au début c'est déroutant.


## La classe de test

```javascript
'use strict';
describe('bricksFactory test', function(){

    describe('when I call bricksFactory', function(){
        beforeEach(module('BrickInventoryApp.factories'));

        it('returns a list of 6 bricks', inject(function(bricksFactory){

           expect( bricksFactory.length ).toEqual( 6 ) ;

        }))
    })

});
```
C'est du BDD, comme RSpec par exemple. Je vois vous renvoie à la documentation de [Jasmine](http://jasmine.github.io/2.0/introduction.html) si vous ne connaissez pas du tout. 

Les 'describe' décrivent des scopes des suites de test. La fonction 'It' declare un test particulier et il peut y avoir plusieurs fonctions de ce type dans le scope d'un bloc 'describe'. Dans la fonction 'It',  'expect' est l'assertion. 

La partie importante pour tester des services ou des factories AngularJS est 
- la déclaration du module pour l'ensemble des 'It' du bloc describe dans beforeEach 
- et l'injection des variables par la fonction '[inject](https://docs.angularjs.org/api/ngMock/function/angular.mock.inject)'. 

## Enfin des tests

La mise en route a été difficile, mais au final ça marche. 

Karma a un autotest. Dès que le code de test ou sous test change, les tests impactés sont relancés. C'est pratique, d'autant plus que le démarrage de la commande est assez long.

Bref, c'est un grand soulagement de ne plus avoir à deviner où j'ai laissé trainer une virgule et de pouvoir vérifier des étapes intermédiaires.

[[images/j2/test-fail-parse.png]]

J'aurais bien encore un peu cassé le code, mais j'ai un outil à finir pour pouvoir ranger les kits Wedo. 

Il me reste quelques points à régler, en particulier : 

- afficher les noms des couleurs
- mettre en place des filtres

