# Modules internes

Ce type de module, contrairement au modules [graphiques](modules-graphiques) et [d'analyses](modules-d'analyses), ne sont pas chargé dynamiquement par le core. Ces modules sont tous chargés de manière statique lors du démarrage de CopyPeste.
Chacun de ces modules constitue une fonctionnalité de CopyPeste. Ces fonctionnalités permettent ensuite de pouvoir être appelé par le module graphique et de les faire exécuter au sein du core.
La liste des modules internes disponibles est listée dans la documentation du [core](framework#core).

Ces modules ont pour vocation à être implémentés par l'équipe du projet CopyPeste, une modification des fichiers sources du core étant nécessaire. Cependant, chaque bonne idée d'ajout de fonctionnalités sera étudiée. Après vérification du code et de la pertinence du module interne, nous pourrons par la suite l'ajouter au projet.

## Développement

Les modules internes, développés en ruby, se doivent de respecter un certain format afin de pouvoir être interagir correctement avec le core.

Tout d'abord, le fichier composant le module interne doit se trouver dans le dossier "**CopyPeste/lib/copy_peste/command/**", par souci de clarté.

Dans le cas où le module nécessiterait d'être découpé en plusieurs fichiers, un dossier portant le même nom que la commande peut être crée dans **CopyPeste/lib/copy_peste/command/**.
Par exemple, le module interne "use_analysis_module.rb" localisé dans **CopyPeste/lib/copy_peste/command/**, pourra permettre la création du dossier "use_analysis_module" localisé dans **CopyPeste/lib/copy_peste/command/**.

Les fichiers ".rb", crées et localisés dans ce dossier pourront être chargé dans le fichier principale du module interne de la manière suivante:

``` ruby
require File.join(CopyPeste::Require::Path.copy_peste, 'command/NOM_DU_MODULE_INTERNE/FICHIER_A_REQUIRE.rb')
```

Ces modules internes fonctionnent en étant "extend" par la classe Command (**CopyPeste/lib/copy_peste/command.rb**). Le module interne doit donc être un module ruby construit de la manière suivante:

``` ruby
module Name
  def run
  end

  def init
  end

  module_function

  def helper
    "Aim of your command."
  end
end
```

### Les méthodes

Comme vous pouvez le constater, les modules internes doivent implémenter 3 méthodes afin de fonctionner correctement:
* **run**: contiens le code à exécuter lors de l'appel de la fonctionnalité.
* **init**: cette méthode sera appelée avant l'appel de la méthode run, elle permet donc d'initialiser les variables nécessaires à son bon fonctionnement.
* **helper**: cette méthode est rendu accessible au module interne **help** et permet de retourner une chaine de caractère expliquant le but de votre commmande. Cette dernière sera affiché lors de l'execution du module interne help.

### Les attributs disponibles

Du fait que chacun de ces modules internes est une extension de la classe Command, certains attributs sont disponibles:
* **cmd**: Contiens la chaine de caractère avec le nom du module interne appelé par le module graphique.
* **opts**: Contiens une liste des options que l'utilisateur a associées à la variable **cmd**.
* **graph_com**: Cet objet contient les méthodes nécessaires au formatage des hashs qui seront destinés à être envoyé au [module graphique](modules graphiques).
* **core_state**: Cet objet contient l'état actuel du core. Il permet de conserver des valeurs persistantes entre chaque appel de modules internes (cf. **CopyPeste/lib/copy_peste/core/core_state.rb**).

 