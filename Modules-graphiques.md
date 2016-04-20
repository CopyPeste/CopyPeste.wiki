# Modules graphiques

Ces modules permettent aux utilisateurs d'interagir avec le framework et par conséquent avec les modules d'analyses.

Liste des différents modules graphiques disponibles.


|Nom|Description| 
|:---:|:-------:|
|Console |Ce module graphique (chargé par défaut) offre à l'utilisateur un shell CopyPeste.|

## Description des différents module

### Le mode console

Le module graphique "console", est l'interface utilisateur proposé par défaut pour le Framework CopyPeste. Ce modules graphique développé par l'équipe du projet CopyPeste, est parametré dans le fichier de configuration du Framework (**CopyPeste/config/framework/default.yml**), dans la variable **modules/graphics/defaults** avec la valeur "**console_mode/console_mode.rb**".

Dans le cas où le fichier de configuration par défaut est utilisé, cette interface utilisateur peut-être utilisé en exécutant la commande suivante dans un terminal:

```bash
ruby copy_peste.rb
```

Cette commande aura pour effet de proposer à l'utilisateur un prompt. Le module graphique attendra alors une commande utilisateur.

|Commande|paramètre(s)|Description|
|---|----|-----------|
|help|None|Affiche les fonctionnalitées implémentées pour ce module graphique.|
|lam|None|Liste les modules d'analyses disponibles.|
|exit|None|Quitte correctement le Framework CopyPeste.|
|use|[Nom du module d'analyse à charger]|Sélectionne le modules d'analyses à utiliser.|
|show_opts|None|Affiche les options disponibles correspondant au module d'analyse chargé ainsi que ses informations (aide et valeur actuelle)|
|set_opts|[Nom de l'option] [Nouvelle valeur]| Edite la valeur d'une option du module d'analyse courant.|
|run|None|Lance l'exécution du module d'analyse courant et des options selectionnées.|


## Développement

Les modules graphiques, développés en ruby, se doivent de respecter un certain format afin de pouvoir être chargé correctement par le core.

Tout d'abord, tous les fichiers composant le module graphiques doivent se trouver dans le dossier "**CopyPeste/modules/graphics/**". De plus, le nom du dossier doit être similaire au nom du module d'analyse. Par exemple le module graphique console_mode se trouve dans le dossier "**CopyPeste/modules/graphics/console_mode/**" et le fichier chargé par le core sera "**CopyPeste/modules/graphics/console_mode/console_mode.rb**".

La localisation de ce dossier des modules graphiques peut être parametré dans le fichier de configuration du Framework (**CopyPeste/config/framework/default.yml**) dans la variable **modules/graphics/dir**. Sa valeur par défaut, comme vu précédement, est "**/modules/graphics/**".

Le fichier chargé par le core doit quant à lui contenir certains éléments essentiel pour son bon fonctionnement. Voici un example:

```ruby
nameGraphicalModule do
  description {
    "This is a console mode graphical module for CopyPeste."
  }

  author { "Team Framework" }

  usage { "Just run it!" }

  init { module.new() }

  impl {
    class module

       def initialize
       end

       def loop
       end

       def running?
       end

       def exec
       end
    end

  }
```

### Les blocks

Les blocks **description**, **authors** et **usage** doivent contenir respectivement une chaîne de caractère avec la description de votre module graphique, le nom de ses auteurs et son utilisation. Ces chaines de caractères pourront être affiché au travers de certaines commande au sein du framework.

Le block **init** quant à lui a pour rôle de retourner l'instance de la classe qu'utilisera le core par la suite pour interagir avec le module graphique.

Le block **impl** est l'endroit où le développeur peut ajouter le code du module graphique. C'est ici que doit se trouver le code de la classe qui est instanciée puis retourné au core, dans le block **init**.

### Le lien entre core et module graphique

### Les requires

Du fait que ces modules sont chargés dynamiquement, les chemins d'accès au fichier avec l'utilisation d'un "require_relative" basique peuvent être incorrecte. De ce fait, au même titre que les modules d'analyses, il est nécessaire d'utiliser le [CpRequire](Framework#les-requires-dynamiques). 