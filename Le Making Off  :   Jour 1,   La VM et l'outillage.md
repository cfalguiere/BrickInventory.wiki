La première question quand on commence ce type de travail, c'est comment je commence et de quoi j'ai besoin pour faire la v0.0.

J'ai jeté un coup d'oeil à WebStorm. C'est un outil puissant mais comme tous les IDE, ça vient avec ses propres contraintes et pour une application aussi simple les besoins sont assez basiques. Donc j'ai préféré commencer avec un tutorial basé sur un squelette [angular-seed](https://github.com/angular/angular-seed) et un éditeur de texte auquel je suis habituée (Lighttable mais ça n'a pas trop d'importance). Le tutorial que j'ai utilisé se trouve là [a-step-by-step-guide-to-your-first-angularjs-app](http://www.toptal.com/angular-js/a-step-by-step-guide-to-your-first-angularjs-app)

Première chose créer un repo Git BrickInventory pour le projet sur mon compte et le cloner, puis aller dans le répertoire du clone.

Cloner le projet [angular-seed](https://github.com/angular/angular-seed) et copier les fichiers dans le projet BrickInventory *sans copier le répertoire .git* (sinon vous écrasez votre repo). Il y a probablement des méthodes plus subtiles, mais Git n'est pas le sujet ici.

La premiére étape est de créer la VM. Je n'installe jamais les environnements de développement pour des expérimentations directement sur ma machine. J'utilise Virtual Box et Vagrant. Si vous être sous Windows, il vous faudra installer en plus msysgit qui fournira un shell bash et l'executable ssh nécessaire à Vagrant.

J'ai constaté plus tard que cette configuration est inhabituelle et pose quelques problèmes de démarrage. La VM est headless, elle n'a pas d'environnement graphique. Je partage le disque de l'hôte avec la VM et j'édite le code depuis l'hôte avec mon éditeur de texte habituel, donc je n'ai pas besoin d'un environnement graphique sur le guest.

```bash
$ vagrant init ubuntu/trusty64
$ vagrant up 
$ vagrant ssh
```
Vous avez maintenant une VM. Pour le moment, je n'ai fait qu'une modification du Vagrantfile pour ajouter un hostname, mais elle est facultative. 

```
  config.vm.box = "ubuntu/trusty64"
  config.vm.hostname = "dev"
```
ça permet simplement d'avoir un nom de machine plus simple dans le guest. Pensez à arrêter la VM par vagrant halt et faire un vagrant reload si vous changez la configuration après coup.

Voici les outils dont on a besoin a priori : 

- node-js et npm, car l'outillage AngularJS est principalement basé dessus
- bower et grunt qui sont les outils de gestion de dépendance et de build. Attention la commande grunt donc vous aurez besoin si vous voulez lancer grunt serve ou grunt test est dans le package grunt-cli et non grunt. En pratique, on n'aura pas besoin de grunt. On n'a pas vraiment besoin d'installer bower car le script d'angular-seed l'installe.
- git même si on utilise git sur le host, car c'est une dépendance de bower
- nodejs-legacy corrige un problème sur certaines plafes-formes. Le nom du binaire de node à changé et certaines commandes semblent avoir besoin de l'ancien nom. ça 
- la raison du nodejs-legacy est expliqué dans l'étape suivante

```
sudo apt-get update
sudo apt-get -y install git 
sudo apt-get -y install nodejs
sudo apt-get install nodejs-legacy 
sudo apt-get -y install npm
sudo npm install -g grunt-cli 
sudo npm install -g bower 

```
Si vous avez copié le projet, ces commandes se trouvent dans un script nommé install-env.bash. Depuis le guest le Vagrantfile et le script bash se trouvent dans /vagrant. Le script est joué à la création de la VM.

TODO provisionner shell