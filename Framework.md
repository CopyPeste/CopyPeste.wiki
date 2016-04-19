# Framework

CopyPeste fonctionne sous la forme d'un Framework qui s’occupe de charger en mémoire les différentes entités du projet et d’effectuer la liaison entre ces dernières.
Tout d'abord, il permet de charger un [modules graphiques](https://github.com/CopyPeste/CopyPeste/wiki/Modules-graphiques)
 par défaut, celui-ci permettant à l'utilisateur d'interagir  avec les différentes fonctionnalités disponible dans CopyPeste. Ces fonctionnalités, également appelés [modules internes](https://github.com/CopyPeste/CopyPeste/wiki/Modules-internes), sont les commandes, en provenance du module graphique, que le [core](Framework#core) du Framework sera en mesure d'interpréter. De plus, c'est au travers de l'exécution de ces modules internes que l'utilisateur pourra lister, configurer, exécuter chaque [modules d'analyses](https://github.com/CopyPeste/CopyPeste/wiki/Modules-d'analyses) disponible au sein du projet CopyPeste.

### Fonctionnement interne

Le fonctionnement interne de CopyPeste se fait au travers de 4 types d’entités que sont le core, les modules graphiques, internes et d'analyses. Lors du démarrage du projet, le core charge en mémoire (à l'aide de la bibliothèque de chargement dynamique) un module graphique par défaut, c’est-à-dire le module avec lequel un utilisateur interagit avec le Framework. Par la suite, chaque requêtes utilisateur sont formatées selon une syntaxe particulière et transmise au Core. Ce dernier va alors analyser cette requête, transmise sous forme d'un hash, et la comparer au modules internes disponibles (eux-même chargés de manière statique au lancement de CopyPeste). Dans le cas où l'une des commandes existe, le Core va exécuter celle-ci et retourner au module graphique le résultat, au travers d'un hash. Si la commande appelée par le module graphique correspond à l'utilisation d'un module d'analyse, le Core va charger dynamiquement ce dernier en mémoire. L'utilisateur sera dans ce cas en mesure de lister et configurer les options du module d'analyse choisi, puis de l'exécuter s'il le souhaite. Au cours de l'exécution d'un module d'analyse, le core lui donnera main jusqu'à ce que son exécution soit finie. De plus, il lui sera possible de demander au module graphique de réaliser certain affichage, sans repasser par le core. Dès lors, le core refera appel au module graphique afin que l'utilisateur puisse de nouveau utiliser une fonctionnalité de CopyPeste.


### Core

### Les requires dynamiques