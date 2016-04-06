
![Logo](http://i67.tinypic.com/1z3pl46.png) 
***

# CopyPeste

CopyPeste est un projet de recherche ayant pour objectif d'analyser l'ensemble des sources de l'arbre des ports d’OpenBSD. En effet, il a été constaté qu'il existait un réel manque de visibilité concernant les possibles redondances, duplications ou encore vulnérabilités contenues dans ces sources.
Afin de réaliser cette recherche, des outils sont développés dans le but de générer des données statistiques sur les sources qui seront analysées. Ces outils d'analyses sont développés et utilisables grâce à un [Framework](https://github.com/CopyPeste/CopyPeste/wiki/Framework) accessible par un mode console.

CopyPeste repose sur une architecture dite "modulaire". Une telle architecture présente l'avantage de pouvoir créer, modifier ou supprimer des éléments du projet indépendamment les uns des autres, dans la mesure où ceux-ci n'affectent pas le fonctionnement du reste du projet.

De son nom courant, "orientée agents", cette architecture se définie par un ensemble d'agents logiciels qui, en plus d'être dotés d'une capacité d'exécution leur étant propre, interagissent et partagent des informations des disponibilités et des objectifs de chacun.
Les différentes briques de CopyPeste s'articulent donc autour d'un composant principal appelé "Core". Ce dernier permet de mettre en relation l'interface de saisie utilisateur et le reste des briques du projet, à savoir: les modules internes et les modules d'analyse. Notre projet intègre également une base de données et une bibliothèque d'algorithmes afin de mener à bien l'analyse des sources de l'arbre des ports d'OpenBSD. Ci-après, un diagramme de paquetage représentant l'architecture du projet.

Pour finir, le [Framework](https://github.com/CopyPeste/CopyPeste/wiki/Framework), les [modules](https://github.com/CopyPeste/CopyPeste/wiki/Modules) et les [bibliothèques](https://github.com/CopyPeste/CopyPeste/wiki/Biblioth%C3%A8que-Algorithm) sont développés de manière à ce que les développeurs/contributeurs souhaitant enrichir l'outil d'analyse puissent le faire de manière simple et intuitive.

## I. Représentation de l’architecture globale


### Schema


## II. Vue logique de l’application

###  A. Vue Globale

**1. Design**
***


Le design de CopyPeste a été pensé de manière à être le plus générique possible puisqu’il est basé sur une architecture agent, c’est-à-dire que le projet est capable de gérer plusieurs types de modules ayant des comportements différents. Il existe aujourd’hui trois types de modules :

* Graphique : Ces modules permettent à l’utilisateur d’interagir avec le projet.

* Interne : Fonctionnalités accessible depuis un module graphique.

* Analyse : C’est au travers de ces modules que s’effectuent les recherches dans l’arbre des ports.

L’intérêt de ce système étant de pouvoir laisser la possibilité à des développeurs externes d’ajouter de nouvelles
fonctionnalités au projet.

**2. Fonctionnement interne**
***


Le fonctionnement interne de CopyPeste ne possède que deux composantes principales. Tout d’abord, le chargement dynamique de modules. Lors du démarrage du projet, seul un module graphique est chargé en mémoire, c’est-à-dire le module avec lequel un utilisateur communique avec le Framework. Par la suite, chaque commande effectuée par l’utilisateur se fera de manière dynamique, c’est-à-dire qu’un module n’est chargé en mémoire que s’il a besoin d’être exécuté.

La deuxième composante est la communication inter thread. En effet, pour que le module graphique et un module d’analyse puisse fonctionner en même temps, chacun de ces modules est exécuté dans un thread différent. Pourtant, certaines informations données par le module d’analyse doivent être transmis à l’utilisateur comme les erreurs ou le temps restant avant la fin d’un module. De ce fait, un système de communication inter thread est mis en place pour
permettre ces échanges.

La force de CopyPeste est qu’en combinant un design intelligent avec un fonctionnement interne très générique, celui-
ci est à présent capable de faire fonctionner n’importe quel types de modules, peu importe ce qu’il est censé faire.

### B. Composants principaux

**1. Composants externes**
***


La majeure partie de CopyPeste est développé avec Ruby (système de threading, gestion des modules, modules d’analyse...). Cependant, le langage C est également utilisé pour le développement des algorithmes, cela permettant de gagner du temps d’exécution.

Côté [base de données](https://github.com/CopyPeste/CopyPeste/wiki/Base-de-donn%C3%A9es), c’est MongoDB qui est utilisé pour stocker les données produites par CopyPeste mais également pour la sauvegarde de diverses informations sur l’arbre des ports.

Pour terminer sur les composants externes au projet, notre Framework utilise également diverse bibliothèques externes Ruby appelé des « Gem ». Par exemple, la gem FFI est utilisé pour faciliter la communication entre les parties des programmes écrits en C avec celles écrits en Ruby.

**2. Composants internes**
***


En plus des composants externes, CopyPeste peut être divisé en plusieurs gros composants internes:

* **Modules d’analyses** : Ces modules permettent d’effectuer diverses analyses sur l’arbre des ports d’OpenBSD. Le FDF (Find Duplicate File) est le premier module de CopyPeste à être développé. Celui-ci permet de trouver les fichiers qui sont en plusieurs exemplaires dans l’arbre des ports. Aujourd’hui, une première version de ce module a été développée et fournit déjà ces premiers résultats.

* **Bibliothèques d’algorithmes** : Le Framework de CopyPeste contiendra plusieurs bibliothèques d’algorithme permettant de simplifier la création de module d’analyse. Une bibliothèque a déjà été créée permettant d’effectuer des analyses sur des chaines de caractères et une seconde est en préparation permettant d’effectuer divers tri de fichiers.

* **Modules graphiques** : Ces modules permettent la communication entre un utilisateur et CopyPeste, d’un côté pour configurer, sélectionner et lancer un module d’analyse, de l’autre pour obtenir des résultats de ce dernier. Le premier module actuellement en développement est le mode console.

* **Communication inter thread** : Pour permette le fonctionnement des différentes parties de CopyPeste, celui-ci a besoin de plusieurs threads. Cependant, les différentes parties du projet ont tout de même besoin de recevoir des informations d’autres parties. Par conséquent, un système de communication inter-thread a été pensé et la première version de celui-ci a été développée.

* **Chargement dynamique de module** : Pour faciliter l’utilisation du projet et réduire la consommation en mémoire du projet, tout CopyPeste n’est pas chargé au démarrage. Par exemple, les modules d’analyse ne sont chargés qu’après une demande explicite de la part de l’utilisateur. Cette partie du projet a été développé.

* **Modules internes** : Chaque utilisateur du projet peut, s’il le souhaite, y ajouter de nouvelles fonctionnalités.
Ces dernières sont appelé modules internes et sont lancés depuis un module graphique. Certains modules sont en cours de développement comme la chargement d’un module en mémoire.

## III. Vue Processus

### Schema !

La partie CPCore contient les modules, il les embarque au démarrage de CopyPeste. Tous les modules héritent d’un type d’interface, permettant au Core de communiquer avec chaque type de module de leur propre manière. Cet héritage donne au Core une façade de communication avec les modules. L’intérêt étant de pouvoir utiliser les modules sans connaître les détails de fonctionnement interne à chacun.

Chaque type de module a sa propre interface et donc sa propre manière de communiquer. CopyPeste étant un projet R&D (Recherche et Développement) d’autres types de modules pourrons être rajoutés durant la réalisation de notre projet.

## IV. Vue données

Le modèle de données de CopyPeste est une des composantes majeures du projet. Celui-ci devant traiter une
grande quantité de fichiers, l’architecture de la base est donc primordiale pour assurer la rapidité du traitement.
Cependant, CopyPeste étant un projet orienté recherche, une partie du modèle présenté dans ce document sera
amené à fortement changer lors du développement du produit. Pour justement assurer la flexibilité de la base, le choix
a été fait d’utiliser le système de base de données orientée document MongoDB. Cependant, MongoDB n’est pas utilisé tel quel dans notre projet mais est encapsulé de la manière MOR, ce qui facilite le développement et l’utilisation de la base.

Voir : [Base de données](https://github.com/CopyPeste/CopyPeste/wiki/Base-de-donn%C3%A9es)