**build/**

Le dossier build permet d'exporter, de "packager" l'application. Un dossier res/ propre à build permet de n'inclure que les assets utiles (il faut les copier manuellement en cas de nouvel asset).
Idem pour les fichiers javascript à inclure, il faut les ajouter manuellement au grunt file (moi je les copiais collais du index.html et je supprimais les balises).


En suite un simple grunt build dans le dossier build permet de générer index.html et separation.min.js qui sont les deux seuls fichiers requis pour déployer l'application, en plus du dossier res.
Pour faire le grunt build sans erreur, il faut installer grunt (npm install -g grunt-cli) et faire un npm install. C'est classique, si vous ne connaissez pas regardez sur Internet à propos de npm et grunt.




**res/**

Les ressources, rien à dire de particulier si ce n'est qu'il y a des vieilles ressources.



**src/**

Les sources.

_main.js_ Le point d'entrée de l'application, c'est commenté.

_rooter.js_ Le chargement et la récupération des ressources.

_var.js_ Les variables globales.

_functions.js_ Les fonctions utilitaires globales.

_lib/_ Les librairies minimifiées utilisées par l'appli (createJS et cocoonJS).

_lib separation/_ La librairie "interne" pour construire l'application. Elle contient toute la gestion de l'affichage des mots, l'affichage de la gui, les évènements souris/tactiles, les animations, la communication avec le serveur, la gestion des codes, etc. Un dossier par thème, assez facile de se repérer.

_Autres dossiers_ C'est chaque partie de l'application : introduction, menu, récit, labo et éditeur. Idem un dossier à chaque fois.