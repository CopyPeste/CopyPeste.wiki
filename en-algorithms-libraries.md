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

Fdupes is an algorithm scanning les data folders to find the duplicated files. It offers several options, like to list, remove or replace the duplicated files. It first compares the sizes of the files and then create partial MD5, then compare byte by byte. This algorithm helps us to find 100% duplicated files.

### Diff

Diff is an algorithm that compare line by line the files. It allows us to calculate a percentage of duplications among the lines of the files.
