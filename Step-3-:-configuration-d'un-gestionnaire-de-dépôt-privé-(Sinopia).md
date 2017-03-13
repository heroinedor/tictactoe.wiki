Reprendre les sources issues du [step 2](https://github.com/heroinedor/tictactoe/wiki/Step-2-:-ajout-d'un-gestionnaire-de-configuration-(Git)) ou se baser sur [ces sources](https://github.com/heroinedor/tictactoe/releases/tag/v1) en lançant la commande suivante : 
> git clone --branch v1 https://github.com/heroinedor/tictactoe.git

Cette étape consiste à configurer un gestionnaire de dépôt privé (Sinopia) afin de stocker les différentes versions du livrable qu'on veut générer. Si cette étape peut paraître inutile pour une personne travaillant seule, elle peut être très importante dans le cadre d'une entreprise où le livrable d'un projet peut servir de dépendances à un autre projet.

Pour cela, suivre les étapes décrites à la [page du projet Sinopia](https://github.com/rlidwka/sinopia#installation), en particulier la partie "installation":

## 1- Installation du dépôt : 
Exécuter la commande suivante :
> npm install -g sinopia

## 2- Lancement de Sinopia : 
Exécuter la commande suivante :
> sinopia

## 3- Configurer Npm : 
Afin que Npm aille chercher ses dépendances dans le dépôt Sinopia et il faut le configurer en exécutant la commande : 
> npm set registry http://localhost:4873/  
 
Dans le cas d'un dépôt installé sur une autre machine (avec l'IP 192.168.0.40 par exemple):
> npm set registry http://192.168.0.40:4873/

Rajouter dans package.json le bloc suivant : 
>   "publishConfig": {  
>    "registry": "http://localhost:4873"  
>  },