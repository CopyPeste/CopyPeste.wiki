## Framework

Le Framework sera la partie du projet qui s’occupera de charger en mémoire et d’effectuer la
liaison entre les différentes sources de données dynamiques de CopyPeste.
D’une part, il sera la porte d’entrée de l’utilisateur vers CopyPeste puisqu’il se chargera de lancer la
console graphique qui permettra à l’utilisateur de communiquer avec les modules d’analyses.
Pour que la console soit utilisable, le Framework devra également charger en mémoire l’ensemble des
modules internes au projet. Ces modules pourront également être chargés à la volée (sans avoir besoin
de redémarrer le Framework) si des modules sont rajoutés par l’utilisateur en cours d’utilisation du
Framework.
Pour terminer, le Framework devra charger et exécuter les modules d’analyse demandés par
l’utilisateur au travers de la console.