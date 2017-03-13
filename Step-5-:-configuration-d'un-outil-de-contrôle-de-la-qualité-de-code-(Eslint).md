Reprendre les sources issues du [step 4](https://github.com/heroinedor/tictactoe/wiki/Step-4-:-ajout-de-tests-automatiques-unitaires-(Jest)-et-end-to-end-(Protractor)) ou se baser sur [ces sources](https://github.com/heroinedor/tictactoe/releases/tag/v2) en lançant la commande suivante : 
> git clone --branch v2 https://github.com/heroinedor/tictactoe.git


Cette étape consiste à rajouter un outil de contrôle de la qualité du code : EsLint

## 1- Installation de eslint-loader : 
Il est plus pratique d'installer directement un loader webpack spécialisé dans eslint : [eslint-loader](https://github.com/MoOx/eslint-loader)
- L'installation se fait via la commande :  

> npm install eslint-loader --save-dev  

Sélectionner les options standard.

- La [section consacrée à l'usage du loader](https://github.com/MoOx/eslint-loader#usage) indique dans le cas du projet qu'il faut privilégier un comportement du type "pre-loader" car il contient déjà un babel-loader.
Le fichier webpack.config.js devra donc être modifié en rajoutant une section "enforce: 'pre'" comme celle de [ce fichier](https://github.com/heroinedor/tictactoe/blob/473a052e92c3261740d48326ffb5ab87e1e8cdd2/webpack.config.js).

## 2- Configuration de eslint : 
Si une commande de type  
> webpack  

ou  

> npm install  

est lancée à ce moment, son exécution sera stoppée car à cette étape toutes les erreurs de style de code sont considérées comme bloquantes dans l'exécution du contrôle par eslint. 
Afin de configurer ESLint pour qu'il ne bloque que sur les erreurs que l'on considère comme bloquantes, il faut rajouter un fichier '.eslintrc.js'. Ce fichier doit contenir les règles de contrôle de style et différencier entre autres celles considérées comme bloquantes ('error') et celles considérées comme non-bloquantes ('warn').

Dans un but pratique (**mais c'est une mauvaise pratique**) les erreurs relevées dans le projet seront toutes passées en non-bloquantes, afin de permettre la suite des exercices.  
Récupérer [ce fichier .eslintrc.js](https://github.com/heroinedor/tictactoe/blob/473a052e92c3261740d48326ffb5ab87e1e8cdd2/.eslintrc.js) et l'installer à la racine du projet.

