# Jour2, Design


Vous prendrez une factory ou un service ?

Le débat était obscur pour moi. Je cherchais comment coder un service et systématiquement je tombais sur cette question. 

Effectivement dans Angular la notion de service est gérée par un *provider* qui garanti qu'il n'y a qu'une seule instance (le comportement de singleton) et ce provider peut être crée de différentes manières, dont *service* et *factory*. Et tout le monde peine à savoir s'il faut créer une factory ou un service.

J'ai enfin compris le débat quand j'ai trouvé cet article très clair (et en français !) [Les différentes façons de créer un service avec AngularJS ](http://www.frangular.com/2012/12/differentes-facons-de-creer-un-service-angularjs.html).

Pour l'application, es choix sont clair : 

- pour la liste des briques j'ai seulement besoin de fournir un objet liste. Je peux simplement faire une factory
- pour la gestion des couleurs et des formes, je vais plutôt implémenter des opérations de conversion code / nom par exemple et là j'ai besoin d'un service

Le schéma suivant montre les interactions entre les objets.

[[images/design.png]]

La première étape va être de refactorer le contrôleur pour isoler la création du repository de briques dans une factory.

[[Lire la suite|LeMakingOf J2#03 Refactoring]]
