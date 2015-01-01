# Jour 2, le test test de la factory 


Le test unitaire s'assure que la liste est bien crée par la factory. Il y a probablement des tests plus intéressant mais le but est de faire marcher un test unitaire.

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
C'est du BDD, comme RSpec par exemple. Je vois vous renvoie à la documentation de [Jasmine](http://jasmine.github.io/2.0/introduction.html) si vous ne connaissez pas du tout. La version utilisée ici est Jasmine 1.3.

Les 'describe' décrivent des scopes des suites de test. La fonction 'It' declare un test particulier et il peut y avoir plusieurs fonctions de ce type dans le scope d'un bloc 'describe'. Dans la fonction 'It',  'expect' est l'assertion. 

La partie importante pour tester des services ou des factories AngularJS est 
- la déclaration du module pour l'ensemble des 'it' du bloc describe dans beforeEach 
- et l'injection des variables par la fonction '[inject](https://docs.angularjs.org/api/ngMock/function/angular.mock.inject)'. 

&nbsp;

La mise en route a été difficile, mais au final ça marche. 

Karma a un autotest. Dès que le code de test ou sous test change, les tests impactés sont relancés. C'est pratique, d'autant plus que le démarrage de la commande est assez long.

Bref, c'est un grand soulagement de ne plus avoir à deviner où j'ai laissé trainer une virgule et de pouvoir vérifier des étapes intermédiaires.

[[images/test-fail-parse.png]]

J'aurais bien encore un peu cassé le code, mais j'ai un outil à finir pour pouvoir ranger les kits Wedo. 

Il me reste quelques points à régler, en particulier : 

- afficher les noms des couleurs
- mettre en place des filtres

[[Lire la suite|LeMakingOf J2#10 Les formes]]