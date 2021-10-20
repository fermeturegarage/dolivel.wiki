# Frameworks Laravel 8

## Mise en place

### Présentation

Laravel est un framework PHP qui évolue très vite, ce mémo devra être adapté en fonction de la version en cours.

### Logiciel Laragon

Laragon est un environnement de serveur local qui permet de démarrer rapidement un projet.
* Apache / PHP / Mysql
* Composer
* Node

Téléchargement et installation de Laragon sous windows :

https://laragon.org/download/index.html

On peut utiliser le terminal en tant que serveur local.

#### Mysql 8

Pour installer une nouvelle version, utiliser un .`zip 64`

Aller dans le dossier `laragon/bin/mysql/mysql[version]`
```
$ mkdir mysql-files
$ bin/mysqld --initialize-insecure –user=mysql
```

### Mise à jour de composer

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

### On démarre un projet Laravel

`Clic droit > Créer un site web rapidement > Laravel`

### Ajout de Vue.js et BootStrap

A partir de la version 6 `Vue.js` et `Bootstrap` ne font plus partie du bundle par défaut.

Une fois composer 2 mis à jour :
```
$ composer require laravel/ui
$ php artisan ui vue
$ php artisan ui bootstrap
$ npm install
$ npm run dev
```

## Fonctionnement basique

### Démarrage du projet

Pour démarrer le projet Laravel on utilise la commande suivante :
```
$ php artisan serve
```

Le site est disponible à l'adresse http://localhost:8000

### Routes et vues

Laravel va vérifier les routes `./routes/web.php` (pour un visiteur web)

Puis exécuter la fonction demandée et en fonction afficher une vue `./resources/views/`

Création d'une nouvelle requête dans `web.php` :
```PHP
// Pour créer une nouvelle vue a-propos par exemple

Route::get('/a-propos', function () {
  return view('a-propos');
});

// Les requêtes peuvent être de types :
GET, POST, PATCH, DELETE ...

// Et un nouveau fichier dans ./resources/views/
a-propos.blade.php
```

### Les paramètres GET

Pour passer un paramètre dans `GET` on utilise `{LE_PARAMETRE}` et on le récupère dans la fonction avec `request('LE_PARAMETRE')` :
```PHP
Route::get('/bonjour/{prenom}', function () {
  return 'Bonjour ' . request('prenom');
});
```

`$_GET['LE_PARAMETRE']` fonctionne également pour récupérer un `GET`.

## Utilisation de Vue.js et Bootstrap (facultatif)

### Initialisation

Pour `Bootstrap` on ajoute dans la balise `<head>` de notre template :
```HTML
<link rel="stylesheet" href="{{ mix('css/app.css') }}" />
```

Et pour `Vue.js` on ajoute avant la fermeture du `</body>` :
```HTML
<script src="{{ mix('js/app.js') }}"></script>
```

### Ajout d'un composant

Pour ajouter un composant on édite le fichier `ressources/js/app.js`

Et on crée les composant dans le dossier `ressources/js/components/`

### Mode production

Pour passer en mode production l'ensemble de `Vue.js` :
```
npm run production
```

## Installation de composer sur Debian 10

Installation
```
$ apt update
$ apt install wget php-cli php-zip unzip
$ wget -O composer-setup.php https://getcomposer.org/installer
$ php composer-setup.php --install-dir=/usr/local/bin –filename=composer
$ composer self-update
```

## Installation Laravel 8 + Node (Laragon)

### Mise à jour de composer

Après avoir installé `Laragon` on met à jour `Composer` :
```
$ composer self-update --stable
```

### Laravel 8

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

### NodeJS

On installe `Node` :
```
$ npm install
$ npm run dev # A faire à chaque ajout ou changement lié à Node
```

### Installation de Jetstream / Livewire / Fortify

On lance l'installation :
```
$ composer require laravel/jetstream
$ php artisan jetstream:install livewire
```

On installe `Jetstrap` pour basculer sur `Bootstrap` :

https://github.com/nascent-africa/jetstrap
```
$ composer require nascent-africa/jetstrap --dev
$ php artisan jetstrap:swap livewire
```

On finalise l'installation :
```
$ npm run dev # Il est demandé de le faire deux fois
$ php artisan migrate
```

On affiche la liste des routes :
```
$ php artisan route:list -c
```

### Fortify + Frontend au choix

Installation de `Fortify` :
```
$ composer require laravel/fortify
$ php artisan vendor:publish --provider="Laravel\Fortify\FortifyServiceProvider"
```

On déclare le `Provider` dans `config/app.php` :
```PHP
App\Providers\FortifyServiceProvider::class,
```

On fait la migration :
```
$ php artisan migrate
```

On configure le fichier `config/fortify.php` pour choisir les options à utiliser :
```PHP
Features::registration(),
Features::resetPasswords(),
Features::emailVerification(),
Features::updateProfileInformation(),
Features::updatePasswords(),
  Features::twoFactorAuthentication([
  'confirmPassword' => true,
]),
```

On ajoute les routes spécifiques à l'authentification dans `FortifyServiceProvider` (`class boot`) :
```PHP
Fortify::registerView(function () {
  return view('auth.login', ['pills' => 'register']);
});
```

La redirection est celle déclarée dans le fichier `config/fortify.php` :
```PHP
'home' => RouteServiceProvider::HOME,
public const HOME = '/home'; # Par défaut
```

Redirections idem pour :
```PHP
Fortify::registerView(function () {
  return view('auth.login', ['pills' => 'register']);});
Fortify::loginView(function () {return view('auth.login');});
Fortify::requestPasswordResetLinkView(function () {
  return view('auth.passwords.email');});
Fortify::resetPasswordView(function ($request) {
  return view('auth.passwords.reset', ['token' => $request->token]);
});
```

### MBD Pro 5

On installe MBD Pro 5 à l'aide de notre Token :
```
$ npm i git+https://oauth2:TOKEN@git.mdbootstrap.com/mdb/standard/mdb-ui-kit-pro-advanced
$ npm install
```

On ajoute à `ressources/js/app.js` :
```JS
// require('./bootstrap');
import * as mdb from 'mdb-ui-kit'; // La totalité
// import { Input } from 'mdb-ui-kit'; // Librairies au choix
```

On ajoute à `ressources/css/app.css` :
```CSS
@import '~mdb-ui-kit/css/mdb.min.css';
```

On Mix l'ensemble :
```
npm run dev
```