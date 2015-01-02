# Jour 2, le bilan

Le bilan, de ces deux jours

L'intention du making of au début était plutôt de faire un retour d'expérience utile pour des gens qui ne connaissent pas Angular et voudraient s'y mettre.

Je me suis rendu compte que documenter le "making of" et au passage le code m'a permis de trouver deux ou trois bugs, et du code mort. 

C'est surtout dans le code du début qu'il y avait des problèmes car il n'est pas testé correctement. Par exemple, l'opération found utilisée pour le comptage n'incrémentait plus après la mise en place du filtrage des lignes complétées parce que j'ai accidentemment écrasé l'incrémentation et par ailleurs show était systématiquement mis à faux car le test était à l'envers. J'ai testé l'application manuellement pendant 1 journée et je ne m'en suis pas rendue compte. C'est quand j'ai voulu expliquer le mécanisme que j'ai compris que quelque chose n'allait pas.

Donc ça sert au moins à ça, même si personne ne lit cette histoire jusqu'au bout.

&nbsp;

### Angular

Pour revenir à Angular qui est l'objet de ce test, j'ai pu faire ce que je voulais en deux jours )et sans grand difficulté et j'ai la joie du travail accompli, j'ai un outil utilisable.

Je ne le compare pas à d'autres frameworks Javascript, vu que je ne les connais que très superficiellement. Le développement d'IHM n'est pas ma spécialité. Pour ce qui est de javascript, je suis passée du développement Javascript brut version 2000 à Angular en 2014.  

Le framework est similaire à d'autres frameworks MVC que j'ai utilisé (JSF, iOS, Android) et il est assez rapide à appréhender. 

Les directives fournies (les ng- ) sont pratiques et ont l'avantage sur les tag-libs de ne pas avoir à réapprendre tout un tas de balises et aussi de pouvoir utiliser des CSS existants basés sur les balises standards.

La notion de module est intéressante pour la structuration du code et l'injection de dépendance simplifie beaucoup les initialisations. C'est magiques, comme toutes les injections de dépendances. Comment a t'on pu vivre sans ? 

J'ai utilisé quelques concepts de base d'Angular mais il reste des points que j'ai ignoré, par exemple les vues, les directives custom, les routes et celà sera surement l'objectifs des refactoring à venir.

Je n'ai pas non plus utilisé de service externe, de source de données ou de mécanisme asynchrone. A tester sur des évolutions futures.

Mais le premier contact est agréable et donne envie de continuer. 

Je ne sais pas ce que ça donne sur la durée (et particulier en terme de performance sur une application plus importante). On verra à l'usage.

&nbsp;

### Javascript 

Javascript reste Javascript, avec ses qualités et ses défauts. 

Je n'en avais pas fait depuis plusieurs années et ça ne me manquait pas vraiment. 

L'absence de compilation et typage le rend très souple, mais un peu plus loin on s'arrache les cheveux à essayer de comprendre les valeurs que l'on reçoit. Dans ce genre de situation les tests unitaires aident énormément à déminer. 

J'ai trouvé certaines parties du code assez indigestes en particulier à cause de la programmation fonctionnelle. Les builders enchaînées, les fonctions en poupée russe et la nécessité de déclarer les fonctions avec le mot clé fonction fait un code difficike à lire et difficile à indenter correctement. Aprés c'est aussi le coding style des exemples. Syntaxiquement, on peut tout aussi bien le remettre à plat.

Il reste que ça aurait été bien pire si j'avais dû m'attaquer au problème sans un framework. Je ne sais même pas par où commencer.


&nbsp;

### L'outillage

L'outillage a été assez pénible à mettre en place principalement à cause des logs assez approximatifs de node et npm.

En plus, le fait de travailler dans une VM est une configuration moins courante ce qui a causé quelques problèmes supplémentaires. 

Mais au final ça marche. Vu le nombre de gens qui utilisent ces outils, j'ai trouvé rapidement sur Stackoverflow les réponses à mes problèmes, ... une fois identifié quelle question je devais poser à Google. Et c'est pour ça que les logs approximatifs sont si génants. 

C'est ce qui m'a motivée à le documenter et à scripter le setup pour d'autres usages (Voir [[Setup]])

&nbsp;

### Les tests 

Pour ce qui est des tests avec Jasmine, ils sont simpkes à écrire. La syntaxe est un peu verbeuse, surtout avec les injects mais on s'habitue.

Le démarrage de *npm test* est terriblement long (probablement à cause de la tentative de mise à jour de toutes les dépendances) mais grace à l'autotest, on ne le subit qu'une fois. Seuls les changements de configuration de Karma (et j'en ai essayé des tas ...) ont nécessité un redémarrage  de *npm test*. Les changements de code sous test et à tester sont détectés. 

Il faudra que je teste le build via grunt et l'intégration dans une usine logicielle (plus par intérêt professionnel que véritable nécessité sur cette application).

Je n'ai pas testé Protractor, ou le test dIHM en général. A mettre, sur la liste lorsque j'aurai résolu les problèmes (le script protractor plante au démarrage). 

&nbsp;

### La synthèse

Je ne regrète pas le temps que j'ai investi, même si il faudra probablement en réapprendre une partie en Angular 2.

C'était très cool une fois lancé et j'ai été surprise de la vitesse à laquelle j'ai pu construire l'IHM sans expérience de Javascript.


