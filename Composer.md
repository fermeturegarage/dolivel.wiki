# Utilisation de Composer

Les commandes les plus utiles de Composer.

Source : [constantin-boulanger.fr](https://constantin-boulanger.fr/composer-les-commandes-utiles-pour-debuter/)

## Init

Permet de créer votre `composer.json` de manière interactive (ou en ligne avec des arguments)

```
composer init
```

## Dump-autoload

Permet de générer l’autoload de votre projet. Si vous n’avez pas besoin de dépendances externes, un simple `composer dump-autoload` suffira au lieu de faire un `composer install`

```
composer dump-autoload
```

À savoir, le composer `dump-autoload` fait partie du process du `composer install`.

## Require

Surement la commande la plus utilisée, elle permet d’installer et d’intégrer un package externe à votre projet.

```
// Installation locale
composer require sinepel/laravel-asana

// Installation globale
composer require global sinepel/laravel-asana
```

Pour chercher une version spécifique d’un package, ce qui peut arriver, pour des raisons de compatibilité notamment, utilisez la commande comme ceci

```
composer require "sinepel/laravel-asana:0.5.1"
```

## Show

Commande assez simple, qui vous permet de lister les paquets installés sur votre projet

```
composer show
```

## Outdated

Permet de lister les paquets obsolètes et qui auraient besoin d’une mise à jour (si possible, à adapter selon votre cas).

```
composer outdated
```

## Update

Assez simple à comprendre, permet de mettre les paquets à jour

```
composer update
```

ou pour mettre à jour un paquet spécifique uniquement

```
composer update sinepel/laravel-asana
```

**À noter**, cette commande peut s’utiliser en **global** également !

## Remove

L’exact opposé de `require;` permet donc de supprimer un package de votre projet. (Peut s’utiliser en **global** également)

```
composer remove sinepel/laravel-asana
```

## Install

Permet d’installer tous les paquets spécifiés dans le fichier `composer.json` en plus de générer l’autoload, etc. Se base se fichier `composer.lock` s’il existe, sinon il le crée. Le fichier `composer.lock` est une version sérialisée du `composer.json` contenant les hashs des versions des paquets désirées, afin d’aller les télécharger plus rapidement pour la prochaine fois.

```
composer install
```
