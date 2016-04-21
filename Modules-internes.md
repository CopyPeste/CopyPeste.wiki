# Modules internes

Ce type de module, contrairement au modules [graphiques](modules-graphiques) et [d'analyses](modules-d'analyses), ne sont pas chargé dynamiquement par le core. Ces modules sont tous chargé de manière statiques lors du démarrage de CopyPeste.
Chacun de ces modules constitue une fonctionnalitées de CopyPeste. Ces fonctionnalitées permettent ensuite de pouvoir être appelé par le module graphique et de les faire exécuter au sein du core.
La liste des modules internes disponibles est lister dans la documentation du [core](framework#core).

Ces modules ont pour vocation à être implémentés par l'équipe du projet CopyPeste, une modification des fichiers sources du core étant nécessaire. Cependant, chaque bonne idées d'ajout de fonctionnalitées seront étudiées. Après vérification du code et de la pertinence du module interne nous pourront par la suite l'ajouter au projet.

## Développement

Les modules internes, développés en ruby, se doivent de respecter un certain format afin de pouvoir être interagir correctement avec le core.

Tout d'abord, le fichier composant le module interne doit se trouver dans le dossier "**CopyPeste/app/commands/**", par soucis de clareté.

Ces modules internes fonctionne en étant "extend" par la classe Command (**CopyPeste/app/commands/command.rb**). Le module interne doit donc être un module ruby construit de la manière suivante:

``` ruby
module Name
  def run
  end

  def init
  end

  def self.extended(mod)
    mod.type << :name
  end
end
```

### Les méthodes

Comme vous pouvez le constater, les modules internes doivent implémenter 3 méthodes afin de fonctionner correctement:
* **run**: contient le code à executer lors de l'appel de la fonctionnalitée.
* **init**: cette méthode sera appelé avant l'appel de la méthode run, elle permet donc d'initialiser les variables nécessaires à son bon fonctionnement.
* **self.extended**: cette méthode de classe permet d'associer à chaque module interne un type. Il est uniquement nécessaire de modifier le nom du symbole.

### Les attributs disponibles

Du fait que chacun de ces module interne sont une extension de la classe Command, certains attributs sont disponnibles:
* **available_cmd**: Cette variable de classe est un hash associant les noms de modules internes à leurs module ruby.
* **cmd**: Contient la chaine de caractère avec le nom du module interne appelé par le module graphique.
* **opts**: Contient une liste des options que l'utilisateur a associé à la la variable **cmd**.
* **graph_com**: Cet objet contient les méthodes nécessaire au formatage des hashs qui seront destiné à être envoyé au [module graphique](modules-graphiques).
* **core_state**: Cet objet contient l'état actuel du core. Il permet de conserver des valeurs persistente entre chaques appel de modules internes (cf. **CopyPeste/app/core/core_state.rb**).
* **update_core_state**: Ce booléen permet, dans le cas où il est initialiser à la valeur `true` dans la méthode **init** du module interne, de spécifier que le core_state a été update. Par conséquent le core doit en sauvegarder sa nouvelle version.


 