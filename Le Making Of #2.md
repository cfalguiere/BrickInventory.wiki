# Jour 1, La VM et l'outillage

La première question quand on commence ce type de travail, c'est comment je commence et de quoi j'ai besoin pour faire la v0.0.

J'ai jeté un coup d'oeil à [WebStorm](https://www.jetbrains.com/webstorm/) C'est un outil puissant mais comme tous les IDE, ça vient avec ses propres contraintes et pour une application aussi simple les besoins sont assez basiques. 

J'ai aussi un peu regardé [Yeoman](http://www.google.fr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CCEQFjAA&url=http%3A%2F%2Fyeoman.io%2F&ei=o9uhVMH3BMXnUsTGgqAL&usg=AFQjCNFbCTU0V_rhzaiUDPFiAf6GpkMZyg&sig2=TeV5sw9h0aMjccNojweCow&bvm=bv.82001339,d.d24). Je l'ai mis sur la liste pour plus tard, une fois que j'aurai expérimenté.

J'ai préféré commencer avec un tutorial basé sur un squelette [angular-seed](https://github.com/angular/angular-seed). J'ai hérité d'un tas de trucs qui ne me servent à rien mais je pars avec une configuration qui marche et mon objectif là est de ne pas perdre trop de temps à monter en compétence. Le tutorial que j'ai utilisé comme base se trouve là [a-step-by-step-guide-to-your-first-angularjs-app](http://www.toptal.com/angular-js/a-step-by-step-guide-to-your-first-angularjs-app).

Vu que je n'utilise pas d'IDE, j'utilise un des éditeurs de texte auquel je suis habituée (Lightable mais ça n'a pas trop d'importance). 

Ce choix fait, on y va.

**Etape 1** : créer un repo Git BrickInventory pour le projet sur mon compte et le cloner, puis aller dans le répertoire du clone. Même sans push, le fait de pouvoir revenir facilement en arrière est pratique quand on ne sai tpas où on va.

**Etape 2** : télécharger le projet [angular-seed](https://github.com/angular/angular-seed) et copier les fichiers dans le projet BrickInventory. Attention à ne pas copier le .git si vous clonez. Une autre option est de télécharger le zip. Il y a probablement des méthodes plus subtiles, mais Git n'est pas le sujet ici.

**Etape 3** : créer la VM. Je n'installe jamais les environnements de développement pour des expérimentations directement sur ma machine. J'utilise Virtual Box et Vagrant. Si vous être sous Windows, il vous faudra installer en plus msysgit qui fournira un shell bash et l'executable ssh nécessaire à Vagrant.

J'ai constaté plus tard que cette configuration est inhabituelle et pose quelques problèmes de démarrage. On verra ça au fur et à mesure.

La création et le lancement de la VM avec Vagrant se fait comme suit.

```bash
$ vagrant init ubuntu/trusty64
$ vagrant up 
$ vagrant ssh
```
Pour le moment, je n'ai fait qu'une modification du Vagrantfile pour ajouter un hostname, mais elle est facultative. 

```
  config.vm.box = "ubuntu/trusty64"
  config.vm.hostname = "dev"
```
Cette confguration permet simplement d'avoir un nom de machine plus simple dans le guest. Par defaut, le host name est une chaine assez longue basée sur de nom la box. C'est assez peu parlant quand on travaille avec plusieurs VM. 

Si vous changez la configuration après un premier démarrage, pensez à arrêter la VM par vagrant halt et faire un vagrant reload 

Vous avez maintenant une VM. 

Voici les outils dont on a besoin a priori pour développer une application AngularJS : 

- node-js et npm, car l'outillage AngularJS est principalement basé dessus
- bower et grunt qui sont les outils de gestion de dépendance et de build. Attention la commande grunt donc vous aurez besoin si vous voulez lancer grunt serve ou grunt test est dans le package grunt-cli et non grunt. Comme on part d'angular-seed on n'a pas vraiment besoin de grunt pour démarrer et bower est installé par le start 
- git même si on manipule le code sur le host, car c'est une dépendance de bower
- nodejs-legacy corrige un problème sur certaines plafes-formes. La raison du nodejs-legacy est expliqué dans la page suivante

Voici le script nécessaire pour mettre en place l'environnement 

```
sudo apt-get update
sudo apt-get -y install git 
sudo apt-get -y install nodejs
sudo apt-get install nodejs-legacy 
sudo apt-get -y install npm
sudo npm install -g grunt-cli 
sudo npm install -g bower 
```

Si vous avez copié le projet BrickInventory, ces commandes se trouvent dans un script nommé install-env.bash.  Le script est lancé automatiquement lors de la création de la VM.

TODO provisionner shell

[Page Suivante](https://github.com/cfalguiere/BrickInventory/wiki/Le-Making-Of-%233)