# Jour 1, enfin une page

Après un reload, Vagrant a fait un peu de magie pour que le port 8000 du guest apparaisse comme le port 8000 de l'hôte. Donc, en principe, la requête http://localhost:8000/app/index.html marche dans un navigateur sur l'hôte. 

&nbsp;

En fait, pas vraiment. Il y a un deuxième problème. Le serveur HTTP utilisé par la commande *npm start* est bindé sur localhost. 

L'echo du *npm start* ci-dessous montre que le http-server (le module npm qui est le serveur embarqué dans le projet) est lancé avec l'option -a localhost.
 
[[images/screenshot-npm-start.png]]

Cela signifie qu'il n'écoute que les requêtes entrantes arrivant sur localhost. Mais dans notre VM, l'interface sur laquelle arrivent les requêtes est eth0, et pas localhost.

TODO schéma des interfaces et ifconfig

&nbsp;

Le contournement est d'utiliser *http-server* directement. Pour cela, il faut l'installer via npm.

```
sudo npm install -g http-server 
```

&nbsp;


On peut maintenant utiliser http-server en ligne de commande. 10.0.2.15  est le numéro d'IP associé à l'interface eth0.

```bash
$ http-server -a 10.0.2.15  -p 8000 -c-1
```

Une version plus générale utilise la commande *hostname* pour récupérer l'IP.

```bash
$ http-server -a $( hostname -I | cut -f1 -d' ')  -p 8000 -c-1
```

&nbsp;

J'ai trouvé plus l'endroit où *start* est défini. 

angular-seed fourni un package.json qui contient cette définition :
```
...
 "scripts": {
	...
    "prestart": "npm install",
    "start": "http-server -a localhost -p 8000 -c-1",
``` 
Il suffit de changer la ligne start en "http-server -a $( hostname -I | cut -f1 -d' ')  -p 8000 -c-1" pour que npm start fonctionne dans la vm.

&nbsp;


Et Voilà !

[[images/app-exemple.png]]

Je n'ai jamais été aussi contante de voir une page aussi moche.

&nbsp;


&nbsp;

L'avantage avec les squelettes moches au départ, c'est qu'on améliore forcément le résultat.

[[Lire la suite|LeMakingOf J1#11 Hello AngularJS]]