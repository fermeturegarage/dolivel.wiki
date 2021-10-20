# Installation et Utilisation
## Espace de développement

On installe Vue-cli, un outil de création de projet Vue-JS
```
$ npm install -g @vue/cli
```

## Création d'un projet

Création d'un projet dans le dossier courant
```
$ vue create mon-projet
$ cd mon-projet
$ npm install
```

Lancement du projet en mode développement sur le port 8080 (toujours en étant situé dans le dossier du projet)
```
$ npm run serve
```

## Création d'un projet Webpack

Création d'un projet dans le dossier courant
```
$ vue init webpack mon-projet
  This will install Vue 2.x version of the template.
  For Vue 1.x use: vue init webpack#1.0 pierre
  ? Project name pierre
  ? Project description A Vue.js project
  ? Author pierre <pierrefay@myemail.com>
  ? Vue build standalone
  ? Install vue-router? No
  ? Use ESLint to lint your code? No
  ? Pick an ESLint preset Standard
  ? Setup unit tests with Karma + Mocha? No
  ? Setup e2e tests with Nightwatch? No
$ cd mon-projet
$ npm install
$ npm run dev # Pour lancer le serveur de développement
$ npm run build # Pour compiler le projet (dossier dist/ créé)
```

Ajouter dans le fichier `build/webpack.dev.conf.js` dans la section `devServer: {`
```
allowedHosts: [
  'mon-projet.com',
  'www.mon-projet.com',
],
```
