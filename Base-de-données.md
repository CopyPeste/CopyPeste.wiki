# Base de données

## Utilité
Cette base possède deux fonctions principales. Premièrement, elle contient des informations pré-calculées comme, par exemple, une représentation organisée de l’arbre des ports. Sauvegarder certaines données permet de gagner du temps de traitement lors du fonctionnement des modules puisque certains traitements ne seront effectués qu’une seule fois, au premier lancement de CopyPeste, plutôt qu'au lancement de chaque module d'analyse.
La seconde fonction de la base de données est de stocker les résultats des modules d'analyses. Ainsi, les futurs modules d'analyses développés pourront se servir des résultats des précédents sans avoir à les relancer.

Le modèle de données de CopyPeste est une des composantes majeures du projet. Celui-ci devant traiter une
grande quantité de fichiers, l’architecture de la base est donc primordiale pour assurer la rapidité du traitement. Pour justement assurer la flexibilité de la base, le choix a été fait d’utiliser le système de base de données orientée document MongoDB au travers de la gem Mongoid.

## Schéma de la base de données

CopyPeste étant un projet orienté recherche, une partie du modèle présenté dans ce document sera amené à fortement changer.

### Module

Contiens la liste des modules installés dans le Framework.

|Nom du champ|Type|Description|
|------------|----|-----------|
|Name|Chaine de caractères|Nom du module|
|Desc|Chaine de caractères|Description du module permettant à l’utilisateur de comprendre son utilité.|
|iDate|Date|Date d’installation|
|uDate|Date|Date de dernière mise à jour|
|url|Chaine de caractères|Url du dépôt git qui contient le module|
|_id|MongoID|Id unique pour chaque document|

***

### File

Cette collection est la représentation simplifiée d’un fichier contenu dans l’arbre des ports. Elle permettra aux modules d’obtenir des informations sur un fichier sans avoir besoin de l’ouvrir ou d’effectuer des calculs sur celui-ci.

|Nom du champ|Type|Description|
|------------|----|-----------|
|Name|Chaine de caractères|Nom du fichier|
|Path|Chaine de caractères|Localisation du fichier dans l’ordinateur. Permet de le retrouver facilement s’il nécessite une analyse approfondie|
|Ext|MongoID d’extension|ID de l’extension. Permet de retrouver l’extension du fichier ainsi que tous les fichiers possédant la même extension que celui-ci|
|Size|Entier|Taille du fichier. Elle est stockée pour éviter de la calculer à chaque analyse|
|_id|MongoID|Id unique pour chaque document|

***

### Extension

Liste des extensions contenues dans l’arbre des ports. Elle permettra aux modules d’obtenir des
informations sur les extensions du système sans avoir à parcourir l’arbre des ports.

|Nom du champ|Type|Description|
|------------|----|-----------|
|Name|Chaine de caractères|Nom de l’extension (exemple: “c”, “cpp”)|
|files|Tableau de MongoID de fichiers|Tableau permettant d’obtenir la liste des fichiers possédant l’extension courante|
|sim|Tableau de MongoID d’extension|Tableau permettant d’obtenir une liste d’extension similaire à l’extension courante (“.h” et “.hh” par exemple)|
|_id|MongoID|Id unique pour chaque document|

***

### Scoring

`File {  // Stockage des fichiers de l'arbre des ports, non changés`
  `id`
  `path`
`}`

`Scoring { // Stockage des résultats de module, le nom peut être différent`
   `module: 'Fdf',                              // nom du module`
   `options: 'ce que le mec a tapé',  // option permettant de savoir ce que veulent dire les résultats`
   `timestamps: 201605311650,      // timestamp permettant de savoir quand le module a été lancé`
   `type: "array",                               // type de résultat à afficher - peut être graph, list ou array`
   `header: ["left", "right", "score"],   // titre des différentes colonnes de l'array`
   `references: [File, File, nil],          // Dans quelle collection chercher les informations de la colonne `
   `// explique comment passer d'une reference à une valeur numérique ou textuelle`
   `transformation: [->(ref, id) { ref.find(id).path }, ->(ref, id) { ref.find(id).pa\  th }, ->(ref, v) { "#{v}%"}],`
   `rows: [[15646, 26464, 28], [654864, 35443, 3], [5648, 648, 5]]  // données à mettre dans le tableau`
`}`
