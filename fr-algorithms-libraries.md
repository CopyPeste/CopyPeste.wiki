# Bibliothèque Algorithme

Cette bibliothèque regroupe un ensemble d’algorithmes spécialisé dans le traitement de
données. Leur but étant de diminuer le temps de développement des futurs modules d’analyse en évitant
que ces algorithmes ne soient développés plusieurs fois (dans chaque module en ayant besoin). De
plus, les algorithmes sont développés en C pour optimiser le temps de traitement des données, puis
encapsulé dans du Ruby pour faciliter leurs utilisations.

### Liste des algorithmes présents dans CopyPeste

* [Distance de Levenshtein ](#levenshtein)
* [R-sync](#r-sync)
* [Fdupes](#fdupes)
* [Diff](#diff)

***

## Description des algorithmes utilisés

### Distance de Levenshtein 

La distance de Levenshtein est une distance mathématique donnant une mesure de la similarité entre deux chaînes de caractères. Elle est égale au nombre minimal de caractères qu'il faut supprimer, insérer ou remplacer pour passer d’une chaîne à l’autre. Cet algorithme nous sert à calculer la distance entre les noms de fichiers. Si la distance est faible, on peut effectuer d'autre traitement sur ces fichiers.

### R-sync

Rsync est un outil de copie de fichiers extrêmement polyvalent. Il copie localement, depuis / vers un hôte sur un shell distant. Il dispose d'un grand nombre d'options qui permettent de contrôler chaque aspect de son comportement et qui lui permettent d'être très flexible. Il est connu pour son algorithme qui réduit le nombre de données à envoyer à travers un réseau en envoyant précisément la différence entre le fichier de destination et le fichier source.
Le Rsync trouve les fichiers à transférer en utilisant un algorithme de "vérification rapide" (par défaut) qui regarde les fichiers dont la taille a été changée ou la dernière date de modification. Tout changement dans les autres attributs est fait sur le fichier de destination directement lorsque la vérification rapide indique que les données du fichier n'ont pas besoin d'être mises à jour.
L'algorithme du Rsync est un algorithme de comparaison de fichiers. Pour cela il découpe le fichier en plusieurs blocs de données de taille S. Pour chaque bloc l'algorithme créer 2 signatures numériques (checksum). Une de 32-bit et une de 128-bit en MD4. L'algorithme compare ensuite ces 2 signatures avec les 2 autres d'un autre fichier et si les 2 signatures des deux blocs des deux fichiers sont identiques dans ce cas-là ces blocs sont identiques. Dans CopyPeste nous utilisons spécifiquement cet algorithme  et il nous permet de comparer des fichiers bloc par bloc rapidement.

### Fdupes

Fdupes est un algorithme qui scan les dossiers donnés pour trouver des fichiers dupliqués. Il dispose de plusieurs options, comme par exemple lister, supprimer ou remplacer les fichiers dupliqués. Il compare d'abord les tailles de fichiers, ensuite une signature MD5 partiel puis complète et termine sur une comparaison byte à byte.
Cet algorithme nous sert à comparer les fichiers afin de savoir si leurs contenus sont parfaitement identiques.


### Diff

Diff est un algorithme qui compare les fichiers ligne par ligne. Nous nous en sommes inspirés pour créer notre propre version, celle-ci réalise une comparaison mot à mot pour chaque ligne et une comparaison de la ligne avec les autres lignes du fichier. Cela nous permettra par la suite de pouvoir connaître le pourcentage de similitude sur le contenu de deux fichiers