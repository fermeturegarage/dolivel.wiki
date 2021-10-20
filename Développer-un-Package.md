# Développement et utilisation d'un Package

## Création de la structure

[Créer un Package](Créer-un-Package)

## Exemple d'une Class Client()

On crée un fichier `Client.php` dans le dossier `src/`

Structure de base : 
```PHP
<?php
namespace Exemple;
class Client
{
  public function hello ()
    {
      return ("Hello World (changement via test) !");
    }
}
```

`namespace Exemple;` # On indique le `namespace` dans lequel on travail

`class Client {}` # On crée une `Class` qui pourra être appelée

## Utiliser le Package dans un projet

On installe le `Package` dans notre projet (avec Composer déjà présent)
```
composer require monpseudo/exemple
```

Pour utiliser le `Package` dans du code `PHP` du projet :

* Au besoin on charge `l'autoload` (inutile dans un framework tel que `Laravel`)
```PHP
require 'vendor/autoload.php';
```

* Utilisation basique
```PHP
use Monpseudo\Exemple\Client; // Name\Space\FichierPHP
$exemple = new Client(); // Class Client() dans le fichier Class.php
echo $exemple->hello();
```

* Utilisation par Alias
```PHP
use Monpseudo\Exemple\Client as Client;
echo Client::hello();

ou

use Monpseudo\Exemple\Client as Client;
$exemple = new Client();
echo $exemple::hello();
```

## Extension Visual Studio Code

L'extension `PHP Namespace Resolver` est pratique pour gérer les `Namespace` du projet