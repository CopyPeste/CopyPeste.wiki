## Base de données

Cette base possèdera deux fonctions principales. Premièrement, elle contiendra des
informations précalculées comme, par exemple, une représentation organisée de l’arbre des ports
d’OpenBSD. Sauvegarder certaines données permettra de gagner du temps de traitement lors du
fonctionnement des modules puisque certains traitements ne seront effectués qu’une seule fois, au
premier lancement du programme, plutôt au lancement de chaque module.
La seconde fonction de cette partie du projet sera de stocker les résultats de l’analyse de chaque
module. Ainsi, les futurs modules développés pourront se servir du résultat des modules précédents
sans avoir à les relancer.
La base de données utilisée sera de type MongoDB.

## Schéma de la base de données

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

### Duplicate

Cette collection sera générée par le module FDF. Elle est la sortie de ce module et permettra de savoir quels
fichiers se retrouvent dupliqués dans le système

|Nom du champ|Type|Description|
|------------|----|-----------|
|files|Tableau de MongoID de fichiers|Tableau permettant de retrouver la liste des fichiers plus ou moins dupliqués|
|per|Entier|Pourcentage de ressemblance entre les fichiers|
|_id|MongoID|Id unique pour chaque document|