Pendant mes vacances j'ai eu une idée pour trier les kits Lego Wedo : faire une application Web qui me simplifie le travail, en particulier le comptage et le repérage du nombre de pièces dans le kit. Le même programme pourrait s'appliquer au comptage des kits Mindstorms, mais pour l'instant gardons un objectif simple.

L'application 
- listera les pièces d'un kit Wedo. Chaque ligne affiche l'image, le nom, la couleur, la quantité 
- lorsque l'on clique sur la ligne, le compte est incrémenté
- lorsque le compte atteint la quantité la ligne n'est plus affichée
- avoir des filtres serait intéressant pour limiter la liste aux pièces d'une certaine couleur ou d'une certaine forme.

Donc voilà au travail. L'interface peut être faite simplement en Angular JS, un bon moyen de s'y mettre. Pas besoin de base de données, le but est simplement de compter les pièces.

Ce making off est un journal de bord, mais il peut aussi être une sorte de tutorial de démarrage pour débutant. Il n'a pas vocation a être maintenu, c'est une expérience faite avec les versions des outils en décembre 2014.

L'hypothèse que je prend est celle de mon expérience : 
- une vague idée de comment fonctionne AngularJS
- une connaissance superficielle de Javascript
- pas de pratique de l'environnement Node
- développement dans une VM sous Linux en local sur ma machine 

J'ai construit cette application en 2 demi-journées qui sont retracées dans les pages suivantes.

TODO insérer l'image de l'application
