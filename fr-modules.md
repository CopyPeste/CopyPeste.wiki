# Modules

CopyPeste est basé sur un système de Framework modulaire. L’intérêt de celui-ci est de pouvoir être
générique à la recherche dans l’arbre des ports et surtout de laisser la possibilité à d’autres
développeurs de participer au projet.
Pour laisser l’opportunité de rajouter des fonctionnalités facilement, notre programme a
une architecture agent. Cette architecture permet d’être modulable, chaque type de module
a sa propre manière de fonctionner.

CopyPeste regroupe, à ce jour, trois types de modules distincts:

###  1. Modules d’analyses

Développés en Ruby et à l’aide de la [bibliothèques d’algorithme](https://github.com/CopyPeste/CopyPeste/wiki/Biblioth%C3%A8que-Algorithme), ces modules effectuent
des analyses sur les codes sources que contient l’arbre des ports d’OpenBSD.

Pour plus de détails : [Modules d'analyses](https://github.com/CopyPeste/CopyPeste/wiki/Modules-d'analyses)

###  2. Modules graphiques

Les modules graphiques permettent à l’utilisateur d'interagir avec les modules d’analyse au travers d’un affichage particulier. Ces derniers ont pour objectif de récupérer les entrées utilisateurs et de les formater selon la syntaxe implémentée par le Core. Une fois la demande utilisateur transmise et traitée par le Core, le module graphique aura pour rôle de récupérer le résultat de cette requête et de l'afficher. Les modules graphiques peuvent avoir plusieurs formes (CLi, Gui,...), cependant CopyPeste fournira par défaut un module graphique sous forme de console.

Pour plus de détails : [Modules graphiques](https://github.com/CopyPeste/CopyPeste/wiki/Modules-graphiques)

###  3. Modules internes

Les modules internes sont les fonctionnalités que le Core peut fournir à tous modules graphiques. Ces fonctionnalités correspondent à une liste de commandes qui peuvent être envoyées par un module graphique au core et interprétées par ce dernier. Le résultat de cet appel sera par la suite retransmis au module graphique afin que celui-ci puisse formater et afficher, les données reçues, à l'utilisateur.

Pour plus de détails : [Modules internes](https://github.com/CopyPeste/CopyPeste/wiki/Modules-internes)