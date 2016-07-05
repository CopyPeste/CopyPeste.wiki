# Modules d'analyses

Ces modules permettent d’effectuer diverses analyses sur l’arbre des ports d’OpenBSD.

Liste des différents modules d’analyse ainsi que leur état d’avancement.

|Nom | Status | Description |
|---------------------|--------|-------------|
|[Find Duplicate Files](#find-duplicate-files)|Optimisation|Ce module a pour but de trouver des fichiers dupliqués|
|[Search project similarities](#search-project-similarities)|Développement|Ce module a pour but de calculer le pourcentage de ressemblance entre plusieurs projets|
|[Find Content Files](#find-content-files)|Développement|Ce module a pour but de vérifier si un morceau de code se retrouve dans d'autre fichiers|

***

## Description des différents modules

### Find Duplicate Files

Ce module est chargé d’enregistrer en base chaque possible duplication, plus ou moins totale des fichiers se trouvant dans l’arbre des ports. Pour se faire, il se servira de l’empreinte système générée lors du premier lancement de CopyPeste, c’est-à-dire qu’il devra faire plusieurs milliers de requêtes GET pour charger en mémoire l’ensemble de ces données. Puisque le nombre de fichiers plus ou moins dupliqué est aujourd’hui inconnu, le nombre de nouvelles entrées en base ne peut qu’être estimé sur ce module. Cependant, au vu de la taille de l’arbre des ports, si 5% des fichiers se trouvent dupliqués, cela représentera tout de même plusieurs milliers d’entrées en base.

### Search Project Similarities

Ici la description du module

### Find Content Files

Ici la description du module

## Développement

Les modules d’analyses, développés en ruby, se doivent de respecter un certain format afin de pouvoir être chargés correctement par le core.   

Tout d’abord, tous les fichiers composant le module d’analyse doivent se trouver dans le dossier **"CopyPeste/modules/analysis/"**. De plus, le nom du dossier doit être similaire au nom du module d’analyse. Par exemple, le module d’analyse fdf se trouve dans le dossier **"CopyPeste/modules/analysis/fdf/"** et le fichier chargé par le core sera **"CopyPeste/modules/analysis/fdf/fdf.rb"**.

La localisation de ce dossier des modules d’analyses peut être paramétrée dans le fichier de configuration du Framework (**CopyPeste/config/framework/default.yml**) dans la variable **modules/analysis/dir**. Sa valeur par défaut, comme vue précédemment, est **"/modules/analysis/"**.

Le fichier chargé par le core doit quant à lui contenir certains éléments essentiels pour son bon fonctionnement. Voici un exemple:

```ruby
nameAnalysisModule do
  description {
    "This is an analysis module for CopyPeste."
  }

  author { "Team Algo" }

  usage { "Just run it!" }

  init { module.new() }

  impl {
  class module

      attr_accessor :options
      attr_accessor :show

      def initialize
      @options = {
          "option1" => {
            :helper => "Option 1",
            :allowed => [0, 1],
            :value => 0
          },
          "option2" => {
            :helper => "Option 2",
            :allowed => [0, 1],
            :value => 0
          }
        }
      end

     def run
     end
  end

  }
```

### Les blocks

Les blocks **description**, **authors** et **usage** doivent contenir respectivement une chaîne de caractère avec la description de votre module d’analyse, le nom de ses auteurs et son utilisation. Ces chaines de caractères pourront être affichées au travers de certaines commandes au sein du framework.

Le block **init** quant à lui a pour rôle de retourner l’instance de la classe qu’utilisera le core, par la suite, pour interagir avec le module d’analyse.

Le block **impl** est l’endroit où le développeur peut ajouter le code du module d’analyse. C’est ici que doit se trouver le code de la classe qui est instanciée puis retournée au core, dans le block **init**.

### Le lien entre core et module d’analyse

L’instance de la classe retournée dans le block **init** (qui sera utilisée par le core) doit implémenter une base nécessaire à son bon fonctionnement.

Tout d’abord, l’attribut **options** doit être accessible en lecture et écriture. Celui-ci doit contenir le hash représentant les options disponibles pour ce module. Chaque option possédera les champs **helper**, **allowed** et **value** équivalent à:
* helper: une chaîne de caractère avec la description de l’option.
* allowed: une liste des valeurs possible, si la liste est vide toute les valeurs seront acceptées.
* value: la valeur par défaut ou celle choisie par l’utilisateur au travers du framework.

L’attribut **show**, également accessible en lecture et écriture, contiendra le `Proc` (ruby) permettant au module d’analyse de demander au module graphique d’afficher un message. Cet appel se faisant comme suit:

```ruby
@show.call "Mon message"
```
Par ailleurs, une méthode publique nommée **run** doit être implémentée dans cette même classe. Celle-ci constituera le point d’entrée du module d’analyse lors de son exécution.

### Les requires

Du fait que ces modules sont chargés dynamiquement, les chemins d’accès au fichier avec l’utilisation d’un "require_relative" basique peuvent être incorrects. De ce fait, au même titre que les modules graphiques, il est nécessaire d’utiliser le [Require](Framework#les-requires-dynamiques) spécifique à CopyPeste. 