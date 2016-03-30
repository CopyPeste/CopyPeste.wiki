## Base de données

Cette base possèdera deux fonctions principales. Premièrement, elle contiendra des
informations précalculées comme, par exemple, une représentation organisée de l’arbre des ports
d’OpenBSD. Sauvegarder certaines données permettra de gagner du temps de traitement lors du
fonctionnement des modules puisque certains traitements ne seront effectués qu’une seule fois, au
premier lancement du programme, plutôt au lancement de chaque module.
La seconde fonction de cette partie du projet sera de stocker les résultats de l’analyse de chaque
module. Ainsi, les futurs modules développés pourront se servir du résultat des modules précédents
sans avoir à les relancer.
La base de données utilisée sera de type MongoDB.
