# Base de données

## Utilité
Cette base possède deux fonctions principales. Premièrement, elle contient des informations pré-calculées comme, par exemple, une représentation organisée de l’arbre des ports. Sauvegarder certaines données permet de gagner du temps de traitement lors du fonctionnement des modules puisque certains traitements ne seront effectués qu’une seule fois, au premier lancement de CopyPeste, plutôt qu'au lancement de chaque module d'analyse.
La seconde fonction de la base de données est de stocker les résultats des modules d'analyses. Ainsi, les futurs modules d'analyses développés pourront se servir des résultats des précédents sans avoir à les relancer.

Le modèle de données de CopyPeste est une des composantes majeures du projet. Celui-ci devant traiter une
grande quantité de fichiers, l’architecture de la base est donc primordiale pour assurer la rapidité du traitement. Pour justement assurer la flexibilité de la base, le choix a été fait d’utiliser le système de base de données orientée document MongoDB au travers de la gem Mongoid.

## Schéma de la base de données

La base de données est utilisées au travers de MongoId et les différents model la composant sont accessible dans `lib/copy_peste/models/`

### FileSystem

Cette collection est la représentation simplifiée d’un fichier contenu dans l’arbre des ports. Elle permettra aux modules d’obtenir des informations sur un fichier sans avoir besoin de l’ouvrir ou d’effectuer des calculs sur celui-ci.

|Nom du champ|Type|Description|
|------------|----|-----------|
|name|String|Nom du fichier|
|path|String|Localisation du fichier dans l’ordinateur. Permet de le retrouver facilement s’il nécessite une analyse approfondie|
|ext|BSON::ObjectId|ID de l’extension. Permet de retrouver l’extension du fichier ainsi que tous les fichiers possédant la même extension que celui-ci|
|size|Integer|Taille du fichier. Elle est stockée pour éviter de la calculer à chaque analyse|

***

### Extension

Liste des extensions contenues dans l’arbre des ports. Elle permet aux modules d’obtenir des
informations sur les extensions du système sans avoir à parcourir l’arbre des ports.

|Nom du champ|Type|Description|
|------------|----|-----------|
|name|String|Nom de l’extension (exemple: “c”, “cpp”)|
|files|Bson::Objectid Array|Tableau permettant d’obtenir la liste des fichiers possédant l’extension courante|

***

### AnalyseResult

Ce model est utilisé pour enregistrer dans la base de données les résultats d’un module de manière standardisé. L’intérêt est ensuite de pour pouvoir les récupérer sous formes de PDF via la commande generate_result ou de pouvoir accéder à ces résultats via un autre module.

|Nom du champ|Type|Description|
|------------|-------|-----------|
|module_name|String|Nom du module|
|options|Hash|Options utilisés lors de l'exécution du module|
|created_at|Mongoid::Timestamps|Date de lancement du module|
|results|Array|Liste des résultats à afficher|

Le champ results peut accepter plusieurs résultats différent:

#### ArrayResult

|Nom du champ|Type|Description|
|------------|-------|-----------|
|header|Array|Liste des titres des colonnes|
|rows|Array of Array|Liste des données du tableau, chaque entrée représentant une ligne|
|title|String| Optionnel. Titre du tableau|

#### TextResult

|Nom du champ|Type|Description|
|------------|-------|-----------|
|text|String|Texte à afficher|

## Results insertion

Un AnalyseResult est passé en paramètre au lancement de chaque module d'analyse:
```
ar = AnalyseResult.new
...
@core_state.analysisModule.run ar
```

Les différents résultats peuvent ensuite être ajouté dans un AnalyseResult de la manière suivante:

```
def run(ar)
  ar.add_text(text: "#{N} files analysed")
  ar.add_array(header: ["Extension", "Duplication number"], rows: [["c", 123], ... ["hh", 654]], title: "Duplication per extension")
end
```

Il n'est ensuite pas nécessaire d’appeler la méthode ar.save! puisque le framework s'en chargera à la fin de l'exécution du module.