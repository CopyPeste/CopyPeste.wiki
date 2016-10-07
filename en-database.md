# Database

## Purpose

This database owns two main functionalities:
* it contains pre-calculated informations like the structure of the ports tree. The purpose is make some kind of cache. It improve the overall execution time of the analyses modules. For example, some operations are triggered when CopyPeste is started instead of doing it when a module runs;
* it saves the results of the analyses modules. Thus, future analyses modules developed could use the results of the pasts launched.

The way we save the data is an important part of our caching. It helps us restrict the files comparison. We can then handles a bigger charge.  
Also, to have more flexibility on the data structure, we chose a NoSQL database MongoDB and the ORM Mongoid.

## Database schema

CopyPeste always evolving depending of the results found, some parts of the documentation related to the database structure may be invalidated.

### Module

Contiens la liste des modules installés dans le Framework.

|Nom du champ|Type|Description|
|------------|----|-----------|
| Name       | Chaine de caractères|Nom du module|
| Desc       | Chaine de caractères|Description du module permettant à l’utilisateur de comprendre son utilité.|
| iDate      | Date|Date d’installation|
| uDate      | Date|Date de dernière mise à jour|
| url        | Chaine de caractères|Url du dépôt git qui contient le module|
| _id        | MongoID|Id unique pour chaque document|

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

Le scoring est utilisé pour enregistrer dans la basse de données les résultats d’un module de manière standardisé pour pouvoir les récupérer sous formes différentes formes (PDF, …).

Le scoring peut utiliser la collection [File](https://github.com/CopyPeste/CopyPeste/wiki/Base-de-donn%C3%A9es#file) en plus de sa propre collection.

|Nom du champ|Exemple|Description|
|------------|-------|-----------|
|module|'FDF'|Nom du module|
|options|'options définis'|Options du module|
|timestamps|201605311650|Date de lancement du module|
|type|"array"|Forme des résultats à afficher. Valeurs disponibles : graph / list / array|
|header|["left", "right", "score"]|Nom des différentes colonnes de l'array|
|references|[File, File, nil]|Où trouver les données si elles existent déjà|
|transformation|[{ ref.find(id).path }, { ref.find(id).path }, { "#{v}%"}]|Opération à effectuer sur les colonnes de l'arrays afin d'afficher les données|
|rows|[15646, 26464, 28], [654864, 35443, 3], [5648, 648, 5]|Données présente dans l'array selon le header. Ici deux fichiers et leurs taux de ressemblance|

