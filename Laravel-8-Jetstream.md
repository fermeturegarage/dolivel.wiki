# Installation de Jetstream / Livewire / Fortify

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
