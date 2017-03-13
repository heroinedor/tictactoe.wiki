Reprendre les sources issues du [step 3](https://github.com/heroinedor/tictactoe/wiki/Step-3-:-configuration-d'un-gestionnaire-de-d%C3%A9p%C3%B4t-priv%C3%A9-(Sinopia)) ou se baser sur [ces sources](https://github.com/heroinedor/tictactoe/releases/tag/v1) en lançant la commande suivante : 
> git clone --branch v1 https://github.com/heroinedor/tictactoe.git

Cette étape consiste à rajouter quelques tests au code : 
- des tests unitaires pour vérifier le fonctionnement des classes React et des fonctions JavaScript
- des tests e2e pour vérifier que l'application fonctionne globalement, une fois déployée sur un serveur

Pour cela, suivre les étapes suivantes :

## 1- Ajouter des tests unitaires Jest : 

- Tout d'abord, afin de mieux organiser les sources et de faciliter les tests, scinder les sources JavaScript en 4 fichiers : 
    - board.js regroupant les sources du composant React Board
    - game.js regroupant les sources du composant React Game
    - func.js regroupant les sources de la fonction transverse : calculateWinner
    - app.js contenant la fonction ReactDOM.render()  

Regrouper board.js et game.js dans un sous répertoire 'component' de src/.  
Déplacer func.js dans un sous répertoire 'util' de src/.  
Laisser app.js à la racine de src/.

Le résultat de cette réorganisation de code peut être retrouvé [ici](https://github.com/heroinedor/tictactoe/tree/0f97d36ce4890e5259ac83571e3b613b4588bf85/src) .

- Installer Jest dans le projet en suivant les [instructions du site](https://facebook.github.io/jest/docs/tutorial-react.html#setup), c'est-à-dire en lançant la commande suivante : 
> npm install --save-dev jest babel-jest babel-preset-es2015 babel-preset-react react-test-renderer

- Enfin, créer un fichier app.test.js dans src/ qui contiendra 3 tests Jest : 
    - un test de rendu  pour chaque composant (Game et Board)
    - un test de succès pour la fonction calculateWinner

Le résultat de l'installation de Jest et de ses sources de test peut être retrouvé [ici](https://github.com/heroinedor/tictactoe/commit/99e0ca967678666046c8b808f24b1637de9e9860) .

## 2- Ajouter des tests e2e Protractor : 


## 3- Configurer Npm pour lancer le tout en 1 seule commande : 