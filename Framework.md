# Framework

CopyPeste fonctionne sous la forme d'un Framework qui s’occupe de charger en mémoire les différentes entités du projet et d’effectuer la liaison entre ces dernières.
Tout d'abord, il permet de charger un [modules graphiques](https://github.com/CopyPeste/CopyPeste/wiki/Modules-graphiques)
 par défaut, celui-ci permettant à l'utilisateur d'interagir  avec les différentes fonctionnalités disponible dans CopyPeste. Ces fonctionnalités, également appelés [modules internes](https://github.com/CopyPeste/CopyPeste/wiki/Modules-internes), sont les commandes, en provenance du module graphique, que le [core](https://github.com/CopyPeste/CopyPeste/wiki/Core) du Framework sera en mesure d'interpréter. De plus, c'est au travers de l'exécution de ces modules internes que l'utilisateur pourra lister, configurer, exécuter chaque [modules d'analyses](https://github.com/CopyPeste/CopyPeste/wiki/Modules-d'analyses) disponible au sein du projet CopyPeste.

### Core

### Les requires dynamiques