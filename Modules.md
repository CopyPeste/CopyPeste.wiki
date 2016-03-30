## Modules

CopyPeste est basé sur un système Framework, l’intérêt étant de pouvoir être
générique à la recherche dans l’arbre des ports et surtout de laisser la possibilité à d’autres
développeurs de participer à notre projet qui sera open source.
Pour laisser l’opportunité de rajouter des fonctionnalités facilement, notre programme aura
une architecture agent. Cette architecture permet d’être modulable, chaque type de module
aura sa propre manière de fonctionner. Ainsi chaque développeur pourra garder la même
logique de développement pour chaque type de module.

CopyPeste regroupe à ce jours trois type de modules distinct

###  1. Modules d’analyses

Développés en Ruby et à l’aide de la [bibliothèques d’algorithme](https://github.com/CopyPeste/CopyPeste/wiki/Biblioth%C3%A8que-Algorithm), ces modules effectueront
des analyses sur les codes sources que contient l’arbre des ports d’OpenBSD. Premier module
développé, le FDF (Find Duplicate Files) sera en charge de rechercher les fichiers dupliqués que
contient l’arbre des ports. De ce module découleront d’autres modules qui permettront d’affiner
les résultats de celui-ci.

Pour plus de détail : [Modules Algorithm](https://github.com/CopyPeste/CopyPeste/wiki/Modules-algorithm)

###  2. Modules graphiques

Présenté sous forme d’une console, le module graphique permettra à l’utilisateur de
simplement interagir avec les modules d’analyse au travers d’une syntaxe particulière. Il aura la
capacité de traiter des commandes comme le lancement et la configuration de modules et permettra
de notifier l’utilisateur des actions, résultats et des possibles erreurs provenant des modules d’analyse
utilisés.

Pour plus de détail : [Modules Framework](https://github.com/CopyPeste/CopyPeste/wiki/Modules-Framework)

###  3. Modules interne

Accessible par l’utilisateur au travers du module graphique, les modules internes seront la liste
des commandes que l’utilisateur pourra utiliser au travers du module graphique.

Pour plus de détail : [Modules Framework](https://github.com/CopyPeste/CopyPeste/wiki/Modules-Framework)