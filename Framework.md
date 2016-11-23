# Framework

CopyPeste fonctionne sous la forme d'un Framework qui s’occupe de charger en mémoire les différentes entités du projet et d’effectuer la liaison entre ces dernières.
Tout d'abord, il permet de charger un [modules graphiques](https://github.com/CopyPeste/CopyPeste/wiki/fr-ui-modules)
 par défaut, celui-ci permettant à l'utilisateur d'interagir  avec les différentes fonctionnalités disponibles dans CopyPeste. Ces fonctionnalités, également appelées [modules internes](https://github.com/CopyPeste/CopyPeste/wiki/fr-internal-modules), sont les commandes, en provenance du module graphique, que le [core](fr-Framework#core) du Framework sera en mesure d’interpréter. De plus, c’est au travers de l’exécution de ces modules internes que l’utilisateur pourra lister, configurer, exécuter chaque [modules d’analyses](https://github.com/CopyPeste/CopyPeste/wiki/fr-analyses-modules) disponible au sein du projet CopyPeste.

### Fonctionnement interne

Le fonctionnement interne de CopyPeste se fait au travers de 4 types d’entités que sont le core, les modules graphiques, internes et d’analyses. Lors du démarrage du projet, le core charge en mémoire (à l’aide de la bibliothèque de chargement dynamique) un module graphique par défaut, c’est-à-dire le module avec lequel un utilisateur interagit avec le Framework. Par la suite, chaque requête utilisateur est formatée selon une syntaxe particulière et transmise au Core. Ce dernier va alors analyser cette requête, transmise sous forme d’un hash, et la comparer au modules internes disponibles (eux-mêmes chargés de manière statique au lancement de CopyPeste). Dans le cas où l’une des commandes existe, le Core va exécuter celle-ci et retourner au module graphique le résultat, au travers d’un hash. Si la commande appelée par le module graphique correspond à l’utilisation d’un module d’analyse, le Core va charger dynamiquement ce dernier en mémoire. L’utilisateur sera dans ce cas en mesure de lister et configurer les options du module d’analyse choisi, puis de l’exécuter s’il le souhaite. Au cours de l’exécution d’un module d’analyse, le core lui donnera main jusqu’à ce que son exécution soit finie. De plus, il lui sera possible de demander au module graphique de réaliser certains affichages, sans repasser par le core. Dès lors que l'exécution du module d'analyse se termine, le core refera appel au module graphique afin que l’utilisateur puisse de nouveau utiliser une fonctionnalité de CopyPeste.


### Core

Afin de fonctionner, le framework CopyPeste utilise son élément principal, appelé core. Cette entité du projet permet en effet, comme expliquer précédemment, de recevoir les interactions utilisateurs provenant du module graphique et de les traiter.

Pour ce faire tous modules graphiques ont accès aux fonctionnalités fournies par le core (également appelées [modules internes](fr-internal-modules)) suivantes:

|Action|Nombre de paramètres|paramètres|Description|
|:---:|:---:|:---:|:---:|
|help|0|None|Affiche les fonctionnalitées implémentées pour ce module graphique.|
|list_analysis_modules|0|None|Liste les modules d'analyses disponibles.|
|exit|0|None|Quitte correctement le Framework CopyPeste.|
|use_analysis_module|1|[n°1 - nom d'un module]|Sélectionne le modules d'analyses à utiliser.|
|show_analysis_mod_options|0|None|Affiche les options disponibles correspondant au module d'analyse chargé ainsi que ses informations (aide et valeur actuelle).|
|set_analysis_mod_options|2|[n°1 - Nom de l'option]  [n°2 - Nouvelle valeur]|Edite la valeur d'une option du module d'analyse courant.|
|run_analysis_module|0|None|Lance l'exécution du module d'analyse courant et des options selectionnées.|

Le core recevra donc un hash en provenance du module graphique contenant le nom de l’action à réaliser, ainsi qu’une liste de paramètres contenant les potentielles options. Ce hash aura le format suivant:

``` ruby
hash = {
  :cmd => "nom de l’action",
  :opts => []
}
```  

### Les requires dynamiques

Le projet CopyPeste permettant de charger des modules de manières dynamiques, les chemins d’accès aux fichiers peuvent être incorrects. Pour pallier à ce problème, notamment lors du développement de modules d’analyses ou graphiques, un module **Require** est accessible (**CopyPeste/lib/copy_peste/require.rb** et **CopyPeste/lib/copy_peste/require/**).

Cette classe permet à tout développeur de modules de spécifier le chemin vers leurs fichiers ou bibliothèques utilisé au travers des méthodes suivantes:

``` ruby
CopyPeste::Require::Path.root       # Retourne le chemin vers CopyPeste/
CopyPeste::Require::Path.base       # Retourne le chemin vers CopyPeste/lib/
CopyPeste::Require::Path.copy_peste # Retourne le chemin vers CopyPeste/lib/copy_peste/
CopyPeste::Require::Path.algorithms # Retourne le chemin vers CopyPeste/algorithms/
CopyPeste::Require::Path.public     # Retourne le chemin vers CopyPeste/public/
CopyPeste::Require::Path.analysis   # Retourne le chemin vers CopyPeste/public/modules/analysis/
CopyPeste::Require::Path.graphics   # Retourne le chemin vers CopyPeste/public/modules/graphics/
```
C'est donc au travers de ces méthodes qu'il est possible de réaliser des requires de manière dynamique. Cela peut par exemple prendre la forme suivante, dans le cas où nous souhaiterions inclure l'algorithme "sort_file" dans notre module d'analyse:

``` ruby
require File.join(CopyPeste::Require::Path.algorithms, 'sort_file')
```