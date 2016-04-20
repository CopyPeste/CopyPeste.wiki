# Modules graphiques

Ces modules permettent aux utilisateurs d'interagir avec le framework et par conséquent avec les modules d'analyses.

Liste des différents modules graphiques disponibles.


|Nom|Description| 
|:---:|:-------:|
|Console |Ce module graphique (chargé par défaut) offre à l'utilisateur un shell CopyPeste.|

## Description des différents module

### Le mode console

Le module graphique "console", est l'interface utilisateur proposé par défaut pour le Framework CopyPeste. Ce modules graphique développé par l'équipe du projet CopyPeste, est parametré dans le fichier de configuration du Framework (**CopyPeste/config/framework/default.yml**), dans la variable **modules/graphics/defaults** avec la valeur "**console_mode/console_mode.rb**".

Dans le cas où le fichier de configuration par défaut est utilisé, cette interface utilisateur peut-être utilisé en exécutant la commande suivante dans un terminal:

```bash
ruby copy_peste.rb
```

Cette commande aura pour effet de proposer à l'utilisateur un prompt. Le module graphique attendra alors une commande utilisateur.

|Commande|paramètre(s)|Description|
|---|----|-----------|
|help|None|Affiche les fonctionnalitées implémentées pour ce module graphique.|
|lam|None|Liste les modules d'analyses disponibles.|
|exit|None|Quitte correctement le Framework CopyPeste.|
|use|[Nom du module d'analyse à charger]|Sélectionne le modules d'analyses à utiliser.|
|show_opts|None|Affiche les options disponibles correspondant au module d'analyse chargé ainsi que ses informations (aide et valeur actuelle)|
|set_opts|[Nom de l'option] [Nouvelle valeur]| Edite la valeur d'une option du module d'analyse courant.|
|run|None|Lance l'exécution du module d'analyse courant et des options selectionnées.|


## Développement