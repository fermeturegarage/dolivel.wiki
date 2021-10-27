# Création d'un package pour Laravel 8

## Espace de développement

On crée un projet Laravel standard dans lequel on va développer les packages
```
$ composer create-project --prefer-dist laravel/laravel NOM_DU_DOSSIER
```

On crée une structure de dossier supplémentaire dans le projet créé
```
packages/
  [Creator or Vendor]/
    [Package name]/
      src/

ex: /packages/mesprojets/test/src
```

On initialise un Composer **dans le dossier du package créé** : `[Package name]`
```
$ composer init

Minimum Stability []: dev
Package Type (e.g. library, project, metapackage, composer-plugin) []: library
License []: GPL-3.0 / MIT / ...
Would you like to install dependencies now [yes]? yes
```

On retourne à l'espace de développement et on ajoute au `composer.json` (en respectant les majuscules) :
```
"autoload": {
  "psr-4": {
    "App\\": "app/",
    "Mesprojets\\Test\\": "packages/mesprojets/test/src"
  }
},

$ composer dump-autoload
```

## Une Class pour le projet

### Création d'une Class

Créer un fichier Class `Client` du projet dans le dossier `src/`

(On peut en créer plusieurs qu'il suffira d'appeler avec le `namespace`)
```
// packages/mesprojets/test/src/Client.php
<?php
  namespace Mesprojets\Test;
  class Client
  {
    public function hello(String $sName)
    {
      return 'Hi ' . $sName . '! How are you doing today?';
    }
  }
```

### Exemple d'utilisation dans Laravel, on ajoute une Route
```
use Mesprojets\Test\Client;

Route::get('/hello/{name}', function ($sName) {
  $client = new Client();
  return $client->hello($sName);
});
```

### Pour résumer

* **Mesprojets** : Nom du créateur ou du fournisseur
* **Test** : Nom du Package
* **Client** : Nom de la `Class` demandée
* **hello()** : Une fonction de la `Class` demandée

## Création du Provider pour le Package

### Création du fichier

Le `Provider` est le point d'entré du Package, il regroupe les informations pour accéder aux Controllers, Views, Migrations, Routes.

On génère le `Provider` dans le dossier principal du dossier, puis on le déplace dans le dossier `src/` du Package
```
$ php artisan make:provider TestServiceProvider

/app/Providers/TestServiceProvider.php > /packages/mesprojets/test/src/
```

* `boot()` : Initialise certaines routes ou ajoute un écouteur d'évènement
* `register()` : Pour lier notre package aux classes à l'intérieur du conteneur de l'application

On pense à modifier le `namespace`
```
App\Providers > Mesprojets\Test
```

### Enregistrement au projet (pour le développement local seulement)

On ajoute le `Provider` à notre projet principal dans `config/app.php`
```
* Application Service Providers...
*/
App\Providers\RouteServiceProvider::class,
Mesprojets\Test\TestServiceProvider::class,
```

### Chargement automatique

Pour créer un chargement automatique du `Provider` on ajoute le chargement dans `composer.json` du Package
```
"autoload": { ... },
"extra": {
  "laravel": {
    "providers": [
      "Mesprojets\\Test\\TestServiceProvider"
    ]
  }
},
```

Maintenant tous ce qui enregistré dans le `ServiceProvider` sera accessible dans l'application

## Fichier de configuration

Todo

## Création de la Migration

Todo

## Créer le Model pour la Table

Todo

## Créer un Controller

Créer et déplacer un `Controller`
```
$ php artisan make:controller TestController

/app/Http/Controllers/TestController.php > /packages/mesprojets/test/src/
```

## Sessions avec Packages

Pour que les sessions s'enregistrent correctement via l'utilisation dans un package il faut ajouter le middleware `web` à toutes les routes

### Middleware sur Routes

Entourer les routes du middleware `web` dans le fichier `web.php` du package
```PHP
Route::middleware(['web'])->group(function () {
  // Toutes les routes
});
```