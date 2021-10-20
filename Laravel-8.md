# Frameworks Laravel 8
## Mise en place
### Présentation

Laravel est un framework PHP qui évolue très vite, ce mémo devra être adapté en fonction de la version en cours.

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
