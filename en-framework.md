# Framework

CopyPeste is working as a framework, handling the loading of its components and the linkage between all of them.  
First of all, it loads a default [ui](en-ui-modules) which allows the user to interact with the different functionalities available in CopyPeste. They are, also named [internal modules](en-internal-modules), the commands the [core](en-framework#core) of the framework can interpret.  
As an overview, those [internal modules](en-internal-modules) could list, configure and run every [analyses modules](en-analyses-modules) available in CopyPeste.


### Internal functionment

CopyPeste works around a set of four entity groups:
- the [core](en-framework#core)
- the [internal modules](en-internal-modules)
- the [ui modules](en-ui-modules)
- the [analyses modules](en-analyses-modules)

When launched, CopyPeste's core loads in its memory (using our dynamic loading tool) a default ui module, which is the user's unique way to interact with the framework. Commands entered are then transmitted to the core, before being evaluated and compared to the available internal modules (which are statically loaded).  
If the command is valid, it is evaluated and the result returns to the ui. In the case of a call to an analysis module, the core will dynamically load the requested one in memory. The user will then be able to interact with it, through the core, to list and configure the options before it get executed (if asked to).  
While an analysis module is running, the flow is controlled by it and not the core. This mean that the ui module is available and/or updated only if the running analysis module do so. When it ends, the behavior of CopyPeste become the same again as when started.


### Core

Afin de fonctionner, le framework CopyPeste utilise son élément principal, appelé core. Cette entité du projet permet en effet, comme expliquer précédemment, de recevoir les interactions utilisateurs provenant du module graphique et de les traiter.

Pour ce faire tous modules graphiques ont accès aux fonctionnalités fournies par le core (également appelées [modules internes](modules-internes)) suivantes:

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