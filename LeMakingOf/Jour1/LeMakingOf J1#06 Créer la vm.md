# Jour 1, création de la VM


Je n'installe jamais les environnements de développement pour des expérimentations directement sur ma machine. J'utilise Virtual Box et Vagrant. 

J'ai constaté en cours de route que cette configuration est inhabituelle car l'hypothèse est généralement faite que l'environnement est directement sur le poste de travail et tout est en localhost. Cela  pose quelques problèmes de démarrage. On verra ça au fur et à mesure.

&nbsp;

La création et le lancement de la VM avec Vagrant se fait comme suit.

```bash
$ vagrant init ubuntu/trusty64
$ vagrant up 
$ vagrant ssh
```

&nbsp;

Pour le moment, je n'ai fait qu'une modification du Vagrantfile pour ajouter un hostname, mais elle est facultative. 

```
  config.vm.box = "ubuntu/trusty64"
  config.vm.hostname = "dev"
```
Cette confguration permet simplement d'avoir un nom de machine plus simple dans le guest. Par defaut, le host name est une chaine assez longue basée sur de nom la box. C'est assez peu parlant quand on travaille avec plusieurs VM. 
 
&nbsp;

Si vous changez la configuration après un premier démarrage, pensez à arrêter la VM par vagrant halt et faire un vagrant reload 

&nbsp;

Si vous avez fait tout ça, normalement vous avez une VM démarrée et vous êtes connectés dessus en ssh, prêts à installer les outils.

&nbsp; 

[[Lire la suite|LeMakingOf J1#07 Installer l'outillage]]

