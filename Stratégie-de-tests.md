# Stratégie de tests

## Types de tests et périmètres

Pour s'assurer du bon fonctionnement de CopyPeste auprès de ses utilisateurs, quatre types de tests sont développés en parallèle du projet:

| Type de test        | Description                                                                                             | Périmètre                     |
|---------------------|---------------------------------------------------------------------------------------------------------|-------------------------------|
| **Test de charge**      | Vérification de la fiabilité des algorithmes en leur faisant traiter de plus en plus de données         | Test des modules d'analyse    |
| **Test de performance** | Vérification du temps de traitement.                                                                    | Test des modules d'analyse    |
| **Test de stabilité**   | Injection des données aléatoires dans le programme (fuzzing)                                            | Couverture complète du projet |
| **Test de régression**  | Assurance que l’ajout de code n’a pas introduit de défaut dans d’autres parties non modifiées du projet | Couverture complète du projet |

## Configuration prérequise

Afin de mener à bien les tests de charge, il est nécessaire de respecter les prérequis listés ci-après:

* Avoir un système d’exploitation OpenBSD fonctionnel possédant CopyPeste
* Au moins une partie de l’arbre des ports d’OpenBSD (minimum 10 Go). 
* Un interpréteur Ruby supportant Ruby 2.2.3

## Types de tests

### Test de charge

**Objectif**  
Le test de charge a pour objectif, de s’assurer de la stabilité du programme et de l’implémentation des algorithmes de CopyPeste sur une grande quantité de données. D’une manière générale, un test de charge permet de mettre à l’épreuve la robustesse d’un programme en lui soumettant un grand nombre de requêtes conséquentes auxquelles ledit programme sera fréquemment confronté lors d'une utilisation normale.  

**Conditions de réalisation**  
Le test de charge se déroulera de la façon suivante : dans un premier temps, le module à évaluer sera testé sur une portion de l’arbre des ports (entre 5 et 10Go), puis la quantité de données à traiter augmentera progressivement (par tranches de 5Go à 10Go) jusqu’à atteindre l’arbre des ports au complet (soit environ 80Go). Si à un moment donné le programme ne supporte pas la charge, le module sur lequel les tests ont été effectués sera renvoyé en développement.  

**Critère de démarrage**  
Les tests de charges démarreront dès lors que le développement d’un module et/ou une bibliothèque de manipulation de fichier seront terminés.  

**Critères de passage/échec**  
Le test de charge est passé avec succès dès lors qu’il est possible de traiter tout l’arbre des ports sans que le programme ne rencontre de problème critique. Il est a contrario considéré comme un échec si la quantité de données n’est pas supportée et que le programme ne répond plus (mémoire vive pleine, « cpu burn », …).  


### Test de performance

**Objectif**  
Le test de performance permet d’analyser le temps d’exécution d'un programme. D’une manière générale, un test de performance est réalisé sur un programme afin d’évaluer son temps de réponse en fonction des requêtes qui lui sont soumises. Celui-ci est alors différent du test de charge dans la mesure où il ne s’agit pas de la stabilité du programme, mais du temps de traitement des données ou des requêtes de l’utilisateur lorsqu’elles sont en très grand nombre et/ou particulièrement couteuses en ressources.   

**Configurations particulières**
* Disposer d’un binaire ou d’un script permettant de chronométrer l’exécution du programme.
* Créer un fichier de logs et/ou un tableau de suivis horodatés afin de conserver des traces des temps d’exécutions

**Critère de démarrage**  
Les tests démarreront dès lors qu’un module sera en développement.    

**Critères de passage/échec**  
Le test de performance est passé avec succès dès lors que le temps d’exécution d’une commande faite par l’utilisateur est inférieur ou égal au résultat précédent. Le premier essai sera considéré comme une référence jusqu’à ce qu’un des tests suivants permette de certifier la réduction du délai de réponse du programme. Une marge sera par la suite établie afin de déterminer si un résultat est acceptable ou non.    


### Test de stabilité

**Objectif**  
Le test de stabilité aura pour but de vérifier qu’un module est correctement codé, et puisse supporter n’importe quel type de données. Ce test sera utilisé pour prévenir tout dysfonctionnement d’un module et ainsi éviter que les modules ne fassent planter le programme, donne de fausses informations ou de mauvais résultats.    

**Conditions de réalisation**  
celui-ci consistera à injecter des données aléatoires dans le programme (fuzzing), et si le programme échoue (en plantant ou en générant une ou plusieurs erreurs) cela indiquera que le module testé n’est pas prêt à être intégré.    

**Critère de démarrage**  
Ce test pourra être lancé dès que la première version d'un module sera terminé.  

**Critères de passage/échec**  
Le test de stabilité sera validé lorsque le module ou la partie modifiée, ne se stop pas ou ne génère pas d'erreurs et donne des résultats cohérents.  


### Test de régression

**Objectif**  
Le test de régression a pour objectif de s’assurer que lorsque du code est ajouté au projet, celui-ci n’introduise pas de défauts ou erreurs dans les autres parties du programme qui n’ont pas été modifiés.     

**Critère de démarrage**  
Ce test pourra être lancé après chaque mise à jour de CopyPeste.    

**Critères de passage/échec**  
Le test de stabilité sera validé lorsque le module ou la partie modifiée, ne se stop pas ou ne génère pas d'erreurs et donne des résultats cohérents.   

## Outils

### Repository de tests

La majorité de Copypeste est développée dans le langage Ruby. De ce fait, le système de test est inclus dans l’arborescence du projet. Ce choix a été fait pour respecter une norme répandue dans la conception de logiciels Ruby.  
CopyPeste ne possède donc pas de “repository de tests” au sens strict du terme, mais chaque dossier de nos arborescences, Framework et modules d’analyses, contient son propre dossier de test. Lorsque les tests ont besoin d’arguments en entrée, textes ou fichiers, ils sont disponibles dans un sous dossier, qui est inclus dans le dossier test, nommé “specs”. Le système de test peut être exécuté de manière automatique depuis la racine du projet.
Les bibliothèques d’algorithmes sont principalement réalisée en langage C, mais elle respecte tout de même l'organisation. En effet, chacune des fonctionnalités offertes par la bibliothèque est encapsulée en Ruby. Ce choix a été fait dans l’optique de faciliter la mise en place et l’utilisation du système de test.  

### Gestion de rejets/erreurs

Nos logiciels de tests sont contenus dans les dossiers de nos deux arborescences Framework et modules d’analyses, cela permet d’avoir un aperçu rapide des différentes méthodes, fonctions, algorithmes, etc... Les utilisateurs de cet outil peuvent donc constater une détérioration du système et donc y remédier rapidement. Pour faciliter la compréhension par les utilisateurs l’outil Cucumber affiche clairement le ou les problèmes rencontrés.  

### Outils d'automatisation des tests

Les projets réalisés en Ruby comportent généralement un ou plusieurs Rakefile. Le Rakefile est un fichier ayant pour objectif d’exécuter des scripts. Son utilisation est simple et se résume bien souvent en une commande:  
```shell 
$> rake script_name 
```
Cucumber a été choisis car celui-ci est évolutif, open sources et permet d’avoir une syntaxe d’affichage générique propre à chaque utilisateur qui pourra ainsi définir sa langue.  

### Outils pour les tests de performance

Dans la même logique que les répertoires de tests, nos tests de performance sont directement inclus dans des dossiers de tests et seront exécutés via Cucumber. Le système de test est systématiquement exécuté avant celui de la performance. Pour pouvoir constater l’amélioration ou la détérioration de la performance de nos parties de Copypeste. De plus, les dossiers “specs” contenant les fichiers de configuration ont le repère sur la vitesse d’exécution des différentes fonctionnalités. Les vitesses d'exécution pouvant évoluer, à la fin de nos tests (si une amélioration est constatée) l’outil proposera de sauvegarder la nouvelle performance.