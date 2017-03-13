Reprendre les sources issues du [Step 1](https://github.com/heroinedor/tictactoe/wiki/Step-1-:-ajout-d'un-outil-de-build-(Webpack)) ou se baser sur [ces sources](http://www.pipobimbo.info/blog/wp-content/uploads/2017/03/Step-1-Webpack-installed.zip)

Cette étape consiste à installer enregistrer le code créé dans un gestionnaire de configuration (Git).
Pour cela, suivre les étapes suivantes :
 
## 1- Installer Git sur la machine : 
Installer Git sur la machine en se basant sur [le site de Git](https://git-scm.com/download).
Un [client Git graphique](https://git-scm.com/downloads/guis) (SourceTree, Git Extensions, ...) peut aussi être installé en plus pour naviguer plus aisément dans le code.  
Pour plus de détails sur l'installation de Git, se reporter aux chapîtres de la documentation sur [l'installation](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) et [la configuration](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup).

## 2- Initialiser et configurer git sur le projet : 
Se placer à la racine du projet et initialiser le dépôt via la commande suivante : 
> git init

Puis créer un fichier .gitignore et le remplir avec le contenu de [cette page](https://github.com/heroinedor/tictactoe/blob/0a69fe2e8a398dbcbca0f8a39ec5ccae1fba89e7/.gitignore).

## 3- Configurer le dépôt distant : 
Afin de pouvoir sauvegarder en ligne les sources du projet, il faut lui ajouter  dépôt distant.
Pour ajouter un dépôt distant GitHub, se baser sur la [documentation GitHub correspondante](https://help.github.com/articles/adding-a-remote/). Sinon se baser sur la documentation officielle de la commande [git remote add](https://git-scm.com/docs/git-remote#git-remote-emaddem)