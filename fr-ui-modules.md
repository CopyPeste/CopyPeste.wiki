# Modules graphiques

Ces modules permettent aux utilisateurs d'interagir avec le framework et par conséquent avec les modules d'analyses.

Liste des différents modules graphiques disponibles.


|Nom|Description| 
|:---:|:-------:|
|Console |Ce module graphique (chargé par défaut) offre à l'utilisateur un shell CopyPeste.|

## Description des différents modules

### Le mode console

Le module graphique "console" est l’interface utilisateur proposée par défaut pour le Framework CopyPeste. Ce module graphique développé par l’équipe du projet CopyPeste, est paramétré dans le fichier de configuration du Framework (**CopyPeste/copy_peste.yml**), dans la variable **modules/graphics/defaults** avec la valeur "**console_mode/console_mode.rb**".

Dans le cas où le fichier de configuration par défaut est utilisé, cette interface utilisateur peut-être chargée en exécutant la commande suivante dans un terminal:

```bash
./bin/copy_peste
```

Cette commande aura pour effet de proposer à l’utilisateur un prompt. Le module graphique attendra alors une commande utilisateur.

|Commande|paramètre(s)|Description|
|---|----|-----------|
|help|None|Affiche les fonctionnalitées implémentées pour ce module graphique.|
|lam|None|Liste les modules d'analyses disponibles.|
|exit|None|Quitte correctement le Framework CopyPeste.|
|use|[n°1 - Nom du module d'analyse à charger]|Sélectionne le modules d'analyses à utiliser.|
|show_opts|None|Affiche les options disponibles correspondant au module d'analyse chargé ainsi que ses informations (aide et valeur actuelle)|
|set_opts|[n°1 - Nom de l'option] [n°2 - Nouvelle valeur]| Edite la valeur d'une option du module d'analyse courant.|
|run|None|Lance l'exécution du module d'analyse courant et des options selectionnées.|


## Développement

Les modules graphiques, développés en ruby, se doivent de respecter un certain format afin de pouvoir être chargés correctement par le core.

Tout d’abord, tous les fichiers composant le module graphique doivent se trouver dans le dossier "**CopyPeste/public/modules/graphics/**". De plus, le nom du dossier doit être similaire au nom du module d’analyse. Par exemple le module graphique console_mode se trouve dans le dossier "**CopyPeste/public/modules/graphics/console_mode/**" et le fichier chargé par le core sera "**CopyPeste/public/modules/graphics/console_mode/console_mode.rb**".

Le fichier chargé par le core doit quant à lui contenir certains éléments essentiels pour son bon fonctionnement. Voici un exemple:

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
       
       def get_events
       end

       def set_debug_mode(bool)
       end

    end

  }
```

### Les blocks

Les blocks **description**, **authors** et **usage** doivent contenir respectivement une chaîne de caractère avec la description de votre module graphique, le nom de ses auteurs et son utilisation. Ces chaines de caractères pourront être affichées au travers de certaines commandes au sein du framework.

Le block **init** quant à lui a pour rôle de retourner l’instance de la classe qu’utilisera le core par la suite pour interagir avec le module graphique.

Le block **impl** est l’endroit où le développeur peut ajouter le code du module graphique. C’est ici que doit se trouver le code de la classe qui est instanciée puis retournée au core, dans le block **init**.

### Le lien entre core et module graphique

L’instance de la classe retournée dans le block init (qui sera utilisée par le core) doit implémenter cinq méthodes publiques, nécessaires à son bon fonctionnement.

Tout d’abord, une méthode **loop** devra être créée. Celle-ci sera appelée par le core afin de réaliser l’affichage et récupérer les interactions utilisateurs. En effet, cette méthode doit retourner un hash contenant les informations sur l’action que le core doit réaliser. Ce hash devra être formaté comme suit:

``` ruby
hash = {
  :cmd => "",
  :opts => []
}
``` 
Ce hash devra contenir le nom d’une des commandes implémentées par le [core](framework#core), sous la forme d’une chaîne de caractère. De plus, les potentielles options associées à cette commande se trouveront dans une liste.

Par la suite, le core executera respectivement la méthode **set_debug_mode** et **get_events**. La première servira à spécifier au module graphique, par l'envoi d'un booléen, si l'affichage des messages de debug (de type "info") doivent être fait. La seconde devra retourner au core un hash contenant l'évenement associé au nom du modules internes executé, lors de sa réalisation.
Par exemple, voice le hash retourné par le module graphique "mode console":

``` ruby
events_to_command = {
    "exit" => "exit",
    "help" => "help",
    "lam" => "list_analysis_modules",
    "set_opts" => "set_analysis_mod_options",
    "show_opts" => "show_analysis_mod_options",
    "use" => "use_analysis_module",
    "run" => "run_analysis_module"
    }
```

D’autre part, cette même classe devra fournir au core une méthode **exec**. Le but de cette commande est de pouvoir interpréter différentes requêtes provenant du core mais également des modules d’analyses.
Cette méthode prendra en paramètre un hash contenant la requête à traiter. Ces hash reçus seront formatés selon le principe suivant:

|Code|source|type|Description|hash|
|:---:|:---:|:---:|:---:|:---:|
|10|core (1)|affichage (0)|Demande d'affichage d'un message provenant du core.|`{:code => code, :data {:output => Message_à_afficher}}`|
|11|core (1)|information (1)|Réception d'un message informatif provenant du core.| `{:code => code, :data {:output => Information}}` |
|12|core (1)|erreur (2)|Réception d'une erreur provenant du core.|`{:code => code, :data {:error_code => code_d'erreur, :error_msg => Message_d'erreur}}`|
|13|core (1)|retour de commande (3)|Réception du retour d'une commande précédement envoyé au core.|`{:code => code, :data {:cmd => commande_source, :output => Résultat_de_la_commande, :isError => booléen}}`|
|20|module d'analyse (2)|affichage (0)|Demande d'affichage d'un message provenant du core.|`{:code => code, :data {:output => Message_à_afficher}}`|
|21|module d'analyse (2)|information (1)|Réception d'un message informatif provenant d'un module d'analyse.|`{:code => code, :data {:output => Information}}`|
|22|module d'analyse (2)|erreur (2)|Réception d'une erreur provenant d'un module d'analyse.|`{:code => code, :data {:error_code => code_d'erreur, :error_msg => Message_d'erreur}}`|

Une fois reçu, le module graphique pourra réaliser le traitement nécessaire afin de répondre aux demandes du core ou des modules d’analyses.

Pour finir, une méthode **running?** devra être implémenté par les modules graphiques. Cette méthode sera utilisée par le core pour déterminer si l’utilisateur a demandé la fermeture du framework CopyPeste ou non. Cette méthode devra retourner la valeur `true` ou `false`.

### Les requires

Du fait que ces modules sont chargés dynamiquement, les chemins d’accès au fichier avec l’utilisation d’un "require_relative" basique peuvent être incorrects. De ce fait, au même titre que les modules d’analyses, il est nécessaire d’utiliser le [Require](fr-Framework#les-requires-dynamiques) spécifique à CopyPeste.