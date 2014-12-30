# Le Making Of

Pendant mes vacances, j'ai eu une idée pour trier les kits Lego Wedo : faire une application Web qui me simplifie le travail, en particulier le comptage et le repérage du nombre de pièces dans le kit. Le même programme pourrait s'appliquer au comptage des kits Mindstorms, mais pour l'instant gardons un objectif simple.

L'application 
- listera les pièces d'un kit Wedo : chaque ligne affiche l'image, le nom, la couleur, la quantité 
- lorsque l'on clique sur la ligne, le compte est incrémenté
- lorsque le compte atteint la quantité la ligne n'est plus affichée
- avoir des filtres serait intéressant pour limiter la liste aux pièces d'une certaine couleur ou d'une certaine forme.

Donc voilà au travail. L'interface peut être faite simplement en Angular JS. C'est un bon moyen de s'y mettre. Pas besoin de base de données, le but est simplement de compter les pièces.

Ce making off est un journal de bord, mais il peut aussi être une sorte de tutorial de démarrage pour débutant. Il n'a pas vocation a être maintenu et il utilise les versions des outils en décembre 2014.

L'hypothèse que je prend est celle de mon expérience : 
- une vague idée de comment fonctionne AngularJS
- une connaissance superficielle de Javascript 
- un peu de pratique de HTML et de framework type Struts ou JSF qui structurent  
- pas de pratique de l'environnement Node
- développement dans une VM sous Linux en local sur ma machine 

J'ai construit cette application en 2 demi-journées. C'est un travail assez simple à refaire si vous voulez l'utilser comme tutorial. 

Les prérequis 
- Vagrant, un provider de VM tel que VirtualBox
- si vous êtes sous Windows, il vous faudra installer en plus msysgit qui fournira un shell bash et l'executable ssh nécessaire à Vagrant
- un editeur de texte supportant Javascript et HTML

Voici un aperçu de l'application terminée :

[[images/app-final.png]]

Le code finalisé se trouve dans le projet associé à ce Wiki [BrickInventory](https://github.com/cfalguiere/BrickInventory)

[Page suivante](https://github.com/cfalguiere/BrickInventory/wiki/Le-Making-Of-%232)