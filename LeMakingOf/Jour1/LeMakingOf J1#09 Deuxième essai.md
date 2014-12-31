# Jour 1, Deuxième essai

Après une tasse de thé, l'installation du contournement, et le téléchargement de tout un tas d'autres modules et composants, retournons plein d'entrain vers notre application exemple pour la voir s'afficher sous nos yeux ébahis à l'adresse http://localhost:8000/app/index.html.

Sauf que non !

Le serveur a bien démarré.
[[images/screenshot-npm-start.png]]

Mais depuis le navigateur sur l'hôte j'ai ça.
[[images/app-not-reachable.png]]

&nbsp;

Mais on avance, le serveur est bien démarré, et une requête avec *curl* montre qu'il répond, quand on est dans la VM.

&nbsp;

Le premier problème est que le serveur HTTP tourne dans la VM. La configuration réseau que l'on utilise (le NAT utilisé par défaut par Vagrant) permet de sortir vers Internet, mais ne permet pas d'entrer sauf spécifiquement sur le port SSH pour que l'on puisse se connecter avec vagrant ssh.

On voit sur le log de démarrage de vagrant up que le port SSH (22) est forwardé sur le port 2200.

[[images/vagrant-startup.png]]

Nous allons faire pareil en changeant la configuration dans le Vagrantfile. Comme le port 8000 n'est pas utilisé sur l'hôte, il n'est pas nécessaire de changer le numéro.

```
config.vm.network "forwarded_port", guest: 8000, host: 8000
```

TODO schéma du forward

&nbsp;

Un reload de la configuration de la VM et on y retourne.

[[Voir la suite|LeMakingOf J1#10 Enfin une page]]
