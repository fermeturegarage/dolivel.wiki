# Mise en place

## Logiciel Laragon

Laragon est un environnement de serveur local qui permet de démarrer rapidement un projet.
* Apache / PHP / Mysql
* Composer
* Node

Téléchargement et installation de Laragon sous windows :

https://laragon.org/download/index.html

On peut utiliser le terminal en tant que serveur local.

### Mysql 8

Pour installer une nouvelle version, utiliser un .`zip 64`

Aller dans le dossier `laragon/bin/mysql/mysql[version]`
```
$ mkdir mysql-files
$ bin/mysqld --initialize-insecure –user=mysql
```

## Mise à jour de composer

On ouvre le terminal et on pointe vers le dossier de laragon `\LARAGON\bin\composer\`
```
// Pour forcer la dernière version stable (conseillé) :
$ composer self-update --stable
// Pour forcer la dernière version 1 :
$ composer self-update -1
// Pour forcer la dernière version 2 :
$ composer self-update -2
// Pour revenir à la dernière version :
$ composer self-update --rollback
```

## On démarre un projet Laravel

`Clic droit > Créer un site web rapidement > Laravel`

## Ajout de Vue.js et BootStrap

A partir de la version 6 `Vue.js` et `Bootstrap` ne font plus partie du bundle par défaut.

Une fois composer 2 mis à jour :
```
$ composer require laravel/ui
$ php artisan ui vue
$ php artisan ui bootstrap
$ npm install
$ npm run dev
```
