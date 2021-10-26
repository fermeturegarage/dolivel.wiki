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

## Class du projet

Créer un fichier Class `Client` du projet dans le dossier `src/`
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

## Exemple d'utilisation dans Laravel, on ajoute une `Route`
```
use Mesprojets\Test\Client;

Route::get('/hello/{name}', function ($sName) {
  $client = new Client();
  return $client->hello($sName);
});
```
