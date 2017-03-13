Reprendre les sources issues du [step 5](https://github.com/heroinedor/tictactoe/wiki/Step-5-:-configuration-d'un-outil-de-contr%C3%B4le-de-la-qualit%C3%A9-de-code-(Eslint)) ou se baser sur [ces sources](https://github.com/heroinedor/tictactoe/releases/tag/v3) en lançant la commande suivante : 
> git clone --branch v3 https://github.com/heroinedor/tictactoe.git

Cette étape consiste à brancher sur le repo Git une chaîne d'intégration continue (TravisCI)

## 0- Préalable : ouverture de compte chez TravisCI
En entreprise, le serveur d'intégration continue est souvent géré en interne et nécessite une configuration particulière. 
Dans le cadre de ce projet et par soucis de praticité, on utilisera TravisCI pour sa capacité à se brancher très facilement sur un compte GitHub.

Il faut pour cela : 
- déjà posséder un compte GitHub et être identifié sur https://github.com
- avoir suivi les steps précédents celui-ci en  : 
    - ayant sauvegardé son code source sur un projet GitHub
    - OU en ayant forké dans github le présent projet ( https://github.com/heroinedor/tictactoe.git )
- se rendre sur <https://travis-ci.org/> 
- s'identifier via le bouton en haut à droite 'Sign in with GitHub'
- se rendre sur la page de son profil : https://travis-ci.org/profile/my-profile
- sélectionner sur cette page le projet sur lequel on veut brancher l'intégration continue

## 1- Configuration basique de l'intégration continue
L'exécution de l'intégration continue est conditionnée par la présence d'un fichier .travis.yml à la racine du projet.

La configuration de ce fichier s'appuiera sur la page dédiée aux [projets en JavaScript](https://docs.travis-ci.com/user/languages/javascript-with-nodejs/)
La première version de cette configuration est basée sur un [fichier très simple](https://github.com/heroinedor/tictactoe/blob/966a37fb24743e1286b384644efb85f3c020cea5/.travis.yml).

Une fois le projet configuré, chaque nouveau push sur une des branches git déclenchera automatiquement un build suivi des tests unitaires sur TravisCI.

