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

CopyPeste's core, centric element of the modularity, is consequently named 'the core' in the documentation. This entity handles the interactions with the user through a [ui module](en-ui-modules) and then execute them.

This behaviour gives the ui modules access to the functionalities of the [internal modules](en-internal-modules) listed under (it may not be fully up to date). Also, it's up to the UI module to implement any interface for them.

|Action|Number of parameters|Parameters|Description|
|:---:|:---:|:---:|:---:|
|help|0|None|List the functionalities available for the ui module.|
|list_analysis_modules|0|None|List available analysis modules.|
|exit|0|None|Exit CopyPeste.|
|use_analysis_module|1|[n°1 - module name]|Loads an analysis module.|
|show_analysis_mod_options|0|None|List the options (and their values) of the loaded analysis module.|
|set_analysis_mod_options|2|[n°1 - Option name]  [n°2 - New option value]|Edits the value of an option for the current analysis module.|
|run_analysis_module|0|None|Starts the execution of the loaded analysis module.|

The core will then receive an object emitted from the ui module containing the actions to perform, along side the parameters set. As an overview of the full documentation related to this part available [here](en-ui-modules#link-between-core-and-ui-module), the transmitted object looks like :  
``` ruby
hash = {
  :cmd => "nom de l’action",
  :opts => []
}
```  

### Dynamic requires

CopyPeste, loading modules dynamically, it breaches Ruby's loading methods. Thus, path to files may be incorrect. Therefore, a [Require module]() (as a Ruby module, not a CopyPeste one) that handles the path finding for your code is available when developing a custom module.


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