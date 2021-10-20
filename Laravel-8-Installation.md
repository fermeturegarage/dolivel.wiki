# Installation Laravel 8 + Node (Laragon)

## Mise à jour de composer

Après avoir installé `Laragon` on met à jour `Composer` :
```
$ composer self-update --stable
```

## Laravel 8

On crée un projet Laravel 8 avec `composer` :
```
$ composer create-project --prefer-dist laravel/laravel exemple-projet
$ cd exemple-projet
```

Configurer le fichier `.env`
```
LOG_CHANNEL=daily # Crée un fichier log par jour
DB_HOST=127.0.0.1 # IP de la base
DB_DATABASE=laravel # Nom de la base
DB_USERNAME=root # Login BDD
DB_PASSWORD= # Mot de passe BDD
```

## NodeJS

On installe `Node` :
```
$ npm install
$ npm run dev # A faire à chaque ajout ou changement lié à Node
```
