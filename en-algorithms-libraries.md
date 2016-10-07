# Algorithms Libraries

We are providing, as today, a library containing a set of algorithms specialised in data analysing. It aims to lower the execution time of the later developed analyses modules, ensuring they are coded once and shared across the modules implementations. Those algorithms sources are in C and then wrapped in a Ruby layer to ease their utilisation.

### Available algorithms list

* [Levenshtein distance](#levenshtein)
* [R-sync](#r-sync)
* [Fdupes](#fdupes)
* [Diff](#diff)

***

## Algorithms description

### Levenshtein 
Levenshtein distance is a mathematical distance giving a similarity score between two strings. It equals the minimal number of characters one side needs to remove/insert/replace to match the other side. This algorithm helps us calculate the distance between file names. If the distance is low, we can perform some deeper screening.

### R-sync

Rsync is a file copy tool extremely multipurpose. It copies locally, from/to a host on a foreign shell. It provides a lot of options allowing to control every aspect of its behaviour and then brings a huge flexibility. It is known for its algorithm that reduce the number of data to transmit through a network by sending precisely the difference between the destination file ans the source file.  
The algorithm finds the files to transmit by using an algorithm of quick checking (by default) that look after the files history (size changing or last modification date). Any change is made to the host's target file directly during the checking.  
Rsync algorithm is a comparison file algorithm. It slices up the files en several chunks. For each of them it create two checksums using different encodings. It then compares those two checksums against the other file ones. If they match, the chunks are equal.  
We use it in CopyPeste to check the duplication of files.

### Fdupes

Fdupes est un algorithme qui scan les dossiers donnés pour trouver des fichiers dupliqués. Il dispose de plusieurs options, comme par exemple lister, supprimer ou remplacer les fichiers dupliqués. Il compare d'abord les tailles de fichiers, ensuite une signature MD5 partiel puis complète et termine sur une comparaison byte à byte.
Cet algorithme nous sert à comparer les fichiers afin de savoir si leurs contenus sont parfaitement identiques.


### Diff

Diff est un algorithme qui compare les fichiers ligne par ligne. Nous nous en sommes inspirés pour créer notre propre version, celle-ci réalise une comparaison mot à mot pour chaque ligne et une comparaison de la ligne avec les autres lignes du fichier. Cela nous permettra par la suite de pouvoir connaître le pourcentage de similitude sur le contenu de deux fichiers