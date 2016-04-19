# CopyPeste
***

CopyPeste est un projet de recherche ayant pour objectif d'analyser l'ensemble des sources de l'arbre des ports d’OpenBSD. En effet, il a été constaté qu'il existait un réel manque de visibilité concernant les possibles redondances, duplications ou encore vulnérabilités contenues dans ces sources.
Afin de réaliser cette recherche, des outils sont développés dans le but de générer des données statistiques sur les sources qui seront analysées. Ces outils d'analyses sont développés et utilisables grâce à un [Framework](https://github.com/CopyPeste/CopyPeste/wiki/Framework) accessible par un mode console.

CopyPeste repose sur une architecture dite "modulaire". Une telle architecture présente l'avantage de pouvoir créer, modifier ou supprimer des éléments du projet indépendamment les uns des autres, dans la mesure où ceux-ci n'affectent pas le fonctionnement du reste du projet.

De son nom courant, "orientée agents", cette architecture se définie par un ensemble d'agents logiciels qui, en plus d'être dotés d'une capacité d'exécution leur étant propre, interagissent et partagent des informations des disponibilités et des objectifs de chacun.
Les différentes briques de CopyPeste s'articulent donc autour d'un composant principal appelé "Core". Ce dernier permet de mettre en relation l'interface de saisie utilisateur (module graphique) et le reste des briques du projet, à savoir: les modules internes et les modules d'analyse. Notre projet intègre également une base de données et une bibliothèque d'algorithmes afin de mener à bien l'analyse des sources de l'arbre des ports d'OpenBSD.

## I. Représentation de l’architecture globale


![Globale](http://i67.tinypic.com/2qth0er.png)


## II. Vue logique de l’application

###  A. Fonctionnement interne

Le fonctionnement interne de CopyPeste se fait au travers de 4 types d’entités que sont le core, les modules graphiques, internes et d'analyses. Lors du démarrage du projet, le core charge en mémoire (à l'aide de la bibliothèque de chargement dynamique) un module graphique par défaut, c’est-à-dire le module avec lequel un utilisateur interagit avec le Framework. Par la suite, chaque requêtes utilisateur sont formatées selon une syntaxe particulière et transmise au Core. Ce dernier va alors analyser cette requête, transmise sous forme d'un hash, et la comparer au modules internes disponibles (eux-même chargés de manière statique au lancement de CopyPeste). Dans le cas où l'une des commandes existe, le Core va exécuter celle-ci et retourner au module graphique le résultat, au travers d'un hash. Si la commande appelée par le module graphique correspond à l'utilisation d'un module d'analyse, le Core va charger dynamiquement ce dernier en mémoire. L'utilisateur sera dans ce cas en mesure de lister et configurer les options du module d'analyse choisi, puis de l'exécuter s'il le souhaite. Au cours de l'exécution d'un module d'analyse, le core lui donnera main jusqu'à ce que son exécution soit finie. De plus, il lui sera possible de demander au module graphique de réaliser certain affichage, sans repasser par le core. Dès lors, le core refera appel au module graphique afin que l'utilisateur puisse de nouveau utiliser une fonctionnalité de CopyPeste.

### B. Composants principaux

**1. Composants externes**
***

La majeure partie de CopyPeste est développé avec Ruby (Framework et certaines parties des modules d'analyses). Cependant, le langage C est également utilisé pour le développement des algorithmes, cela permettant de gagner du temps d’exécution.

Côté [base de données](https://github.com/CopyPeste/CopyPeste/wiki/Base-de-donn%C3%A9es), MongoDB est utilisé pour stocker les données produites par CopyPeste mais également pour la sauvegarde de diverses informations sur l’arbre des ports.

Pour terminer sur les composants externes au projet, notre Framework utilise également diverse Gem comme, par exemple, la gem FFI qui est utilisé pour faciliter la communication entre les parties des programmes écrits en C avec celles écrits en Ruby.

**2. Composants internes**
***

En plus des composants externes, CopyPeste peut être divisé en plusieurs gros composants internes:

* **Modules d’analyses** : Ces modules permettent d’effectuer diverses analyses sur l’arbre des ports d’OpenBSD. Le FDF (Find Duplicate File) est le premier module de CopyPeste à être développé. Celui-ci permet de trouver les fichiers qui sont en plusieurs exemplaires dans l’arbre des ports. Aujourd’hui, une première version de ce module a été développée et fournit déjà ces premiers résultats.


* **Modules internes** : Chaque utilisateur du projet peut, s’il le souhaite, y ajouter de nouvelles fonctionnalités.
Ces dernières sont appelé modules internes et sont lancés depuis un module graphique.

* **Modules graphiques** : Ces modules permettent la communication entre un utilisateur et CopyPeste, d’un côté pour configurer, sélectionner et lancer un module d’analyse, de l’autre pour obtenir des résultats de ce dernier. Le premier module actuellement en développement est le mode console.

* **Chargement dynamique de module** : Pour faciliter l’utilisation du projet et réduire la consommation en mémoire du projet, tout CopyPeste n’est pas chargé au démarrage. Par exemple, les modules d’analyse ne sont chargés qu’après une demande explicite de la part de l’utilisateur. Cette partie du projet a été développé.

* **Bibliothèques d’algorithmes** : Le Framework de CopyPeste contiendra plusieurs bibliothèques d’algorithme permettant de simplifier la création de module d’analyse. Une bibliothèque a déjà été créée permettant d’effectuer des analyses sur des chaines de caractères et une seconde est en préparation permettant d’effectuer divers tri de fichiers.

## III. Vue Processus

![Vue processus](http://i66.tinypic.com/2wcqjp5.png)

La partie CPCore contient les modules, il les embarque au démarrage de CopyPeste. Tous les modules héritent d’un type d’interface, permettant au Core de communiquer avec chaque type de module de leur propre manière. Cet héritage donne au Core une façade de communication avec les modules. L’intérêt étant de pouvoir utiliser les modules sans connaître les détails de fonctionnement interne à chacun.

Chaque type de module a sa propre interface et donc sa propre manière de communiquer. CopyPeste étant un projet R&D (Recherche et Développement) d’autres types de modules pourrons être rajoutés durant la réalisation de notre projet.