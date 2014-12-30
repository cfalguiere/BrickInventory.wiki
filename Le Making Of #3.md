# Jour 1, Premier contact avec NodeJS

Comme on démarre avec un squelette, il est possible de lancer l'application squelette pour voir ce que ça donne.

Si on se déplace dans le répertoire brickInventory on voit les répertoires du projet : *app* qui contient l'application à déployer, *bower_components*, *node_modules* et *e2e-tests* dans lequel [angular-seed](https://github.com/angular/angular-seed) a mis les tests.

Le déploiement d'une application AngularJS n'est pas très compliqué. La plupart du temps, il suffit de copier le répertoire *app*.  Pour le développement, c'est encore plus simple, il est possible de démarrer le serveur web embarqué dans le projet en utilisant npm start dans le répertoire racine de l'application (brickInventory).

```bash
$ npm start
```

La commande télécharge un grand nombre de modules npm, puis se termine avec ça : 

[[images/screenshot-npm-start-error.png]]

Je dois dire que je n'ai jamais compris l'engouement pour Node et là le premier contact a été difficile. Que peut bien être une "weird error 127" ou "1" ? quel est le code erreur au final ?

Après une rapide recherche sur Internet, "This failure might be due to the use of legacy binary "node"" indique que certaines commandes utilisent toujours le binaire anciennement nommé *node* et le contournement est d'installer node-legacy qui fourni le lien symbolique.

Retrospectivement, la ligne importante est au début de la copie d'écran.

<pre><code>node install.js

sh: 1: node: not found
</code></pre>

Effectivement, on voit que ce qu'il essaye de faire c'est d'appeler node, et la réponse du shell est que node n'existe pas.
Mais ça n'est pas vraiment l'information la plus visible dans le log.

Après une tasse de thé, l'installation du contournement, et le téléchargement de tout un tas d'autres modules et composants, retournons plein d'entrain vers notre application exemple pour la voir s'afficher sous nos yeux ébahis à l'adresse http://localhost:8000/app/index.html.

Sauf que non !

[[images/screenshot-npm-start.png]]


[[images/app-not-found.png]]

Mais on avance, le serveur est bien démarré, et un curl montre qu'il répond, quand on est dans la VM.

Le premier problème est le serveur HTTP tourne dans la VM. La configuration réseau que l'on utilise (le NAT utilisé par défaut par Vagrant) permet de sortir vers Internet, mais ne permet pas d'entrer sauf spécifiquement sur le port SSH pour que l'on puisse se connecter avec vagrant ssh.

On voit sur le log de démarrage de vagrant up que le port SSH (22) est forwardé sur le port 2200.

[[images/vagrant-startup.png]]

Nous allons faire pareil en changeant la configuration dans le Vagrantfile. Comme le port 8000 n'est pas utilisé sur l'hôte, il n'est pas nécessaire de changer le numéro.

```
config.vm.network "forwarded_port", guest: 8000, host: 8000
```

Après un reload, Vagrant a fait un peu de magie pour que le port 8000 du guest apparaisse comme le port 8000 de l'hôte. Donc, en principe, la requête http://localhost:8000/app/index.html marche dans un navigateur sur l'hôte. 

En fait, pas vraiment, car il y a un deuxième problème. Le serveur HTTP utilisé par la commande *npm start* est bindé sur localhost. 


L'echo du *npm start* ci-dessous montre que le http-server (le module npm qui est le serveur embarqué dans le projet) est lancé avec l'option -a localhost.
 
[[images/screenshot-npm-start.png]]


Cela signifie qu'il n'écoute que les requêtes entrantes arrivant sur localhost. Mais dans notre VM, l'interface sur laquelle arrivent les requêtes est eth0, et pas localhost.

Le contournement est d'utiliser http-server directement. Pour cela, il faut l'installer via npm.

```
sudo npm install -g http-server 
```

On peut maintenant utiliser http-server en ligne de commande. 10.0.2.15  est le numéro d'IP associé à l'interface eth0.

```
$ http-server -a 10.0.2.15  -p 8000 -c-1
```

Et Voilà !

[[images/app-exemple.png]]

Je n'ai jamais été aussi contante de voir une page aussi moche.

[Page Suivante](https://github.com/cfalguiere/BrickInventory/wiki/Le-Making-Of-%234)
