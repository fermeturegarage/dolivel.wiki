# Créer application Android :

## Installation

### On installe Ionic sur notre machine

[Ionic Framework](https://ionicframework.com)

```bash
$ npm install -g @ionic/cli
```

### Nouveau projet Ionic

```bash
$ ionic start
```

## Développement

On développe son application ...

### On build Android

Si le dossier existe déjà on supprime et on refait

```bash
$ ionic capacitor add android
```

## Création de l'APK

### On ouvre avec Android Studio

[Android Studio](https://developer.android.com/studio)

```bash
$ npx cap open android
```

### On test l'application

`Run` -> `Run 'app'` ou `Maj + F10`

### On crée l'APK

`Build` -> `Build Bundle(s) APK(s)` -> `Build APK(s)`
