# Fortify + Frontend au choix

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
