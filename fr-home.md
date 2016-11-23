# CopyPeste
***

CopyPeste est un projet de recherche ayant pour objectif d’analyser l’ensemble des sources de l’arbre des ports d’OpenBSD. En effet, il a été constaté qu’il existait un réel manque de visibilité concernant les possibles redondances, duplications ou encore vulnérabilités contenues dans ces sources.
Afin de réaliser cette recherche, des outils sont développés dans le but de générer des données statistiques sur les sources qui seront analysées. Ces outils d’analyses sont développés et utilisables grâce à un [Framework](https://github.com/CopyPeste/CopyPeste/wiki/fr-Framework) accessible par un mode console.

CopyPeste repose sur une architecture dite « modulaire ». Une telle architecture présente l’avantage de pouvoir créer, modifier ou supprimer des éléments du projet indépendamment les uns des autres, dans la mesure où ceux-ci n’affectent pas le fonctionnement du reste du projet.

De son nom courant, « orientée agents », cette architecture se définit par un ensemble d’agents logiciels qui, en plus d’être dotés d’une capacité d’exécution leur étant propre, interagissent et partagent des informations des disponibilités et des objectifs de chacun.
Les différentes briques de CopyPeste s’articulent donc autour d’un composant principal appelé [Core](fr-framework#core). Ce dernier permet de mettre en relation l’interface de saisie utilisateur ([module graphique](fr-modules-graphiques)) et le reste des briques du projet, à savoir : les [modules internes](modules-internes) et les [modules d’analyse](modules-d'analyses). Notre projet intègre également une base de données et une bibliothèque d’algorithmes afin de mener à bien l’analyse des sources de l’arbre des ports d’OpenBSD.

## I. Représentation de l’architecture globale


![Globale](http://i67.tinypic.com/2qth0er.png)


## II. Composants principaux

**1. Composants externes**
***

La majeure partie de CopyPeste est développée avec Ruby (Framework et certaines parties des modules d’analyses). Cependant, le langage C est également utilisé pour le développement des algorithmes, cela permettant de gagner du temps d’exécution.

Côté [base de données](https://github.com/CopyPeste/CopyPeste/wiki/Base-de-donn%C3%A9es), MongoDB est utilisé pour stocker les données produites par CopyPeste mais également pour la sauvegarde de diverses informations sur l’arbre des ports.

Pour terminer sur les composants externes au projet, notre Framework utilise également divers Gem comme, par exemple, la Gem FFI qui est utilisée pour faciliter la communication entre les parties des programmes écrits en C avec celles écrites en Ruby.

**2. Composants internes**
***

En plus des composants externes, CopyPeste peut être divisé en plusieurs composants internes. Tout d’abord, au vu de l’architecture modulaire du projet CopyPeste les principales composantes sont ses [modules](modules). Nous pouvons séparer ces modules en deux catégories. La première constitue les modules chargés dynamiquement ([modules graphiques](Modules-graphiques) et [modules d’analyses](Modules-d’analyses)). La seconde concerne les modules présents de manière statique dans le framework, tous chargé au lancement de celui-ci ([modules internes](Modules-internes)).

Par ailleurs, le framework de CopyPeste contiendra plusieurs [bibliothèques d’algorithme](bibliothèque-algorithme) permettant de simplifier la création de modules d’analyse. Une bibliothèque a déjà été créée permettant d’effectuer des analyses sur des chaines de caractères et une seconde est en préparation permettant d’effectuer divers tris de fichiers.

