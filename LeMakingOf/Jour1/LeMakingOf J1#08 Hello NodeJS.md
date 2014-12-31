# Jour 1, Hello NodeJS

Comme on démarre avec un squelette, il est possible de lancer l'application squelette pour voir ce que ça donne.

Si on se déplace dans le répertoire brickInventory on voit les répertoires du projet : *app* qui contient l'application à déployer, *bower_components*, *node_modules* et *e2e-tests* dans lequel [angular-seed](https://github.com/angular/angular-seed) a mis les tests.

&nbsp;

Le déploiement d'une application AngularJS n'est pas très compliqué. La plupart du temps, il suffit de copier le répertoire *app*.  Pour l'éxécuter en développement, c'est encore plus simple, il est possible de démarrer le serveur web embarqué dans le projet en utilisant npm start dans le répertoire racine de l'application (brickInventory).

```bash
$ npm start
```

La commande télécharge un grand nombre de modules npm, puis se termine avec ça : 

[[images/screenshot-npm-start-error.png]]

Je dois dire que je n'ai jamais compris l'engouement pour Node et là le premier contact a été difficile. Que peut bien être une "weird error 127" ou "1" ? quel est le code erreur au final ?

&nbsp;

Après une rapide recherche sur Internet, "This failure might be due to the use of legacy binary "node"" indique que certaines commandes utilisent toujours le binaire anciennement nommé *node* et le contournement est d'installer node-legacy qui fourni le lien symbolique.

&nbsp;

Retrospectivement, la ligne importante est au début de la copie d'écran.

<pre><code>node install.js

sh: 1: node: not found
</code></pre>

Effectivement, on voit que ce qu'il essaye de faire c'est d'appeler node, et la réponse du shell est que node n'existe pas.
Mais ça n'est pas vraiment l'information la plus visible dans le log.

&nbsp;


OK je lance l'installation du contournement et pause.

```bash
sudo apt-get install -y node-legacy
```

&nbsp;

[[Voir la suite|LeMakingOf J1#09 Deuxième essai]]