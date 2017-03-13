Reprendre les sources issues du [Step 0](https://github.com/heroinedor/tictactoe/wiki/Step-0-:-R%C3%A9cup%C3%A9ration-des-sources-et-installation-en-local).

Cette étape consiste à installer l'outil de build Webpack.
Pour cela, suivre les étapes suivantes :
 
## 1- Séparer le code en 3 fichiers :  
- le HTML dans index.html
- le CSS dans style.css
- et le JavaScript dans app.js  

Vérifier que le jeu fonctionne toujours en ouvrant index.html.

La solution peut être trouvée [ici](https://github.com/heroinedor/tictactoe/tree/32110771ea5772f3253177cace636a4eb238edfa/src)

## 2- Rajouter le support de NPM :  
A la racine du projet, créer un répertoire src/ et y regrouper les 3 fichiers précédemment créés.
Ajouter à la racine du projet, un fichier package.json comme [celui-ci](https://github.com/heroinedor/tictactoe/commit/c9be409fdf9f98660e2011461b28e728cb4f75b3#diff-b9cfc7f2cdf78a7f4b91a753d10865a2).
Vérifier le fonctionnement du build via npm en lançant la commande 
> npm install

NB : L'installation de NPM suppose que NodeJS est déjà installé sur la machine. La création du fichier package.json peut s'appuyer sur le site https://docs.npmjs.com/getting-started/using-a-package.json

## 3- Rajouter le support de Webpack :  
Ajouter à la racine du projet, un fichier webpack.config.js  comme [celui-ci](https://github.com/heroinedor/tictactoe/commit/c9be409fdf9f98660e2011461b28e728cb4f75b3#diff-b9cfc7f2cdf78a7f4b91a753d10865a2)  
Vérifier le fonctionnement du build via webpack en lançant la commande 
> webpack

NB : la version utilisée ici est Webpack 1.14, actuellement dépréciée. Nous passerons à Webpack 2 dans une prochaine étape.

L'installation de Webpack 1 peut aussi se faire en s'appuyant sur le site
http://webpack.github.io/docs/tutorials/getting-started/, et notamment la partie "A config file"

