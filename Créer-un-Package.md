# Développement en local

On crée un dossier local qui contiendra notre Package `exemple`

## Génération du fichier `composer.json`

On se place en ligne de commande à la racine du projet et on initialise Composer
```
composer init
```

On indique les informations de notre Package

Pour l'exemple (les `[]` affichent vos infos par défaut) :
```
$ Package name (<vendor>/<name>) [***/***]: monpseudo/exemple
$ Description []: Un exemple de Package
$ Author [******<***@***>, n to skip]: John Smith <john@smith.com>
$ Minimum Stability []: dev
$ Package Type (e.g. library, project, metapackage, composer-plugin) []: library
$ License []: MIT
```

Il est ensuite demandé de définir les dépendances (facultatif `yes` ou `no`)
```
$ Would you like to define your dependencies (require) interactively [yes]? yes
$ Search for a package: php
$ Enter the version constraint to require (or leave blank to use the latest version): >=7.4
```

Puis les dépendances pour le développement (facultatif `yes` ou `no`)
```
$ Would you like to define your dev dependencies (require-dev) interactively [yes]? no
```

On défini le dossier vers lequel le `namespace` pointera (généralement `src/`)
```
$ Add PSR-4 autoload mapping? Maps namespace "Monpseudo\Exemple" to the entered relative path. [src/, n to skip]: src/
```

Validation du fichier composer.json qui va être créé
```
$ Do you confirm generation [yes]? yes
$ Would you like to install dependencies now [yes]? yes/$ 
```

## Installation de l'environnement

On utilise simplement `install` qui va installer les paquets spécifiés et générer `l'autoload`
```
composer install
```

## Structure obtenue

On obtient la structure de dossier suivante
```
src # Dossier qui va contenir les Class et notre code
vendor # Les dépendances nécessaires qui ont été installées
composer.json # La structure Composer du Package
composer.lock # La structure générée qui accélère composer install
```

## Envoyer le Package à Packagist

Après avoir commité le code sur `Github` :
* On se connecte à [packagist.org](https://packagist.org/)
* On soumet un nouveau Package [packagist.org/packages/submit](https://packagist.org/packages/submit)
* L'URL est celle du `Repository` sur `Github` : git@github.com:monpseudo/exemple.git

On automatise la mise à jour sur `Packagist` à chaque nouveau commit :
* Aller sur le `Repository`
* Aller sur la page « Settings »
* Aller sur l’onglet « Services Hooks »
* Choisir `Packagist`
* Remplir les informations
* Valider