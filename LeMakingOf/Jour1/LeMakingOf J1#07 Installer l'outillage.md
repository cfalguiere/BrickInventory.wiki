# Jour 1, installation de l'outillage


Voici les outils dont on a besoin a priori pour développer une application AngularJS : 

- **node js** et **npm**, car l'outillage AngularJS est principalement basé dessus

- **bower** et **grunt** qui sont les outils de gestion de dépendance et de build. 

- **git** même si on manipule le code sur le host, car c'est une dépendance de bower



Attention la commande grunt donc vous aurez besoin si vous voulez lancer grunt serve ou grunt test est dans le package grunt-cli et non grunt. 

Comme on part d'angular-seed on n'a pas vraiment besoin de grunt pour démarrer et bower est installé par le scripting angular-seed.

&nssp;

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

L'ajout de nodejs-legacy corrige un problème sur certaines plafes-formes. La raison du nodejs-legacy est expliqué dans les pages suivantes.


Si vous avez copié le projet [BrickInventory](https://github.com/cfalguiere/BrickInventory), ces commandes se trouvent dans un script finalisé nommé [install-env.bash](https://github.com/cfalguiere/BrickInventory/blob/master/install-env.bash).  Le script est lancé automatiquement lors de la création de la VM car il est inclus dans le Vagrantfile. Si vous lancez 'vagrant up', la VM sera crée et l'outillage sera installé dans le même temps. 

&nbsp;

Avant d'en arriver là, j'ai installé manuellement.

&nsbsp;

[[Voir la suite|LeMakingOf J1#08 Hello NodeJS]]