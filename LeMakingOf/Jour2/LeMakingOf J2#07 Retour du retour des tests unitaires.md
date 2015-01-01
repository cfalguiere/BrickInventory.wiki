y.
# Jour2, le retoru du retour des tests unitaires

Bon ça ne marche pas non plus.

Mais pas de panique ! C'était plus ou moins prévisible. Lancer firefox headless nécessite une configuration particulière. Le plan B ne marche pas, passons au plan C, PlantomJS.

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

Yes ... ça marche !!! 

[[images/test-fail-module-not-found.png]]

Si, si, ça marche. Le test échoue, ça veut dire que le test a été lancé !!!

&nbsp;

Bizarrement, je n'ai rien installé pour utiliser PhantomJS, il a l'air de venir avec Firefox. 

Les modules npm comme karma-phantomjs-launcher sont également téléchargés tout seuls par gestion des dépendances lors du lancement de 'npm test'.

&nbsp;

Et au fait le code test ? 

Hmmm, ça peut attendre.

Allez, 1 tartine, 2 barres de chocolat, un demi-litre de thé pour tenir le coup, et normalement on devrait avoir un test avant ce soir.

[[Lire la suite|LeMakingOf J2#08 Test Reloaded]]