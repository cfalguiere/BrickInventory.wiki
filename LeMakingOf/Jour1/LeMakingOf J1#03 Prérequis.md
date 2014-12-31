# Les prérequis

Ce making-of est un journal de bord, mais il peut aussi être une sorte de tutorial de démarrage pour débutant. Attention, il n'a pas vocation a être maintenu et il utilise les versions des outils en décembre 2014.

J'ai construit cette application en 2 demi-journées. C'est un travail assez simple à refaire si vous voulez l'utilser comme tutorial. 

&nbsp;

## Les connaissances de base

L'hypothèse que je prend est celle de mon niveau quand j'ai commencé
 
- une expérience de développeur Java/JEE incluant un peu de pratique des frameworks Web mais sans plus
- une vague idée de comment fonctionne AngularJS
- une connaissance superficielle de Javascript 
- un peu de pratique de HTML 
- de la curiosité



&nbsp;

## Les prérequis techniques

L'environnement est dans une VM sous Linux en local sur ma machine. 

La première raison est que je n'installe pas la plupart des outils sur ma machine, sinon au bout de 6 mois c'est le chaos. 

La seconde c'est que de cette manière, l'environnement est plus facile à reproduire ailleurs même sous différents OS. 

&nbsp;

Il faut principalement les outils qui vont gérer la VM. Le reste sera installé par script.

- Vagrant
- un provider de VM tel que VirtualBox
- si vous êtes sous Windows, il vous faudra installer en plus msysgit qui fournira un shell bash et l'executable ssh nécessaire à Vagrant
- un editeur de texte supportant Javascript et HTML
- au moins 4 Go de RAM, si possible 8 (à cause de la VM qui va mobiliser 1 Go dès son démarrage)

&nbsp;

## Mettre en place l'environnement

Si vous voulez rapidement récupérer l'environnement en état de marche, vous pouvez télécharger le projet de ce wiki. Les scripts de création de l'environnement (Vagrantfile et le script bash dans la racine) vous permettront de créer un environnement fonctionnel même si vous ne voulez pas l'application codée.

Voir [[Setup]] pour plus d'information.

## En route

&nbsp;

Si vous voulez découvrir les premiers pas avec AngularJS, le parcours commence ici

&nbsp;

[[Lire la suite|LeMakingOf J1#04 IDE ou pas]]


