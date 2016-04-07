# Modules Algorithme

Ces modules permettent d’effectuer diverses analyses sur l’arbre des ports d’OpenBSD.

Liste des différents modules d'analyse ainsi que leur état d'avancement.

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

## Utilisation

## Développement
