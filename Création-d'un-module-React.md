# Création d'un module React (NPM)

[Article source](https://www.pluralsight.com/guides/react-typescript-module-create)

## Mise en place du squelette

On initialise le projet avec [npm init](https://docs.npmjs.com/cli/v8/commands/npm-init)
```console
$ mkdir monprojet
$ cd monprojet
$ npm init
```

On crée le point d'entrée du module -> nom du fichier défini dans `package.json`, ex: `"main": "index.js",`
```jsx
// index.js (pour l'exemple, c'est le point d'entrée du module)
module.export = {
  testMethod: function(param) {
    return "Hello " + param;
  }
};
```

## Ajout de Type-script

### Configuration

On installe `Type-script` dans le projet avec [npm install](https://docs.npmjs.com/cli/v8/commands/npm-install)
```console
$ npm i -D typescript # -D, --save-dev : Le paquet ne sera installé qu'en développement
```

On crée le fichier de configuration de Type-script

```json
{
  "compilerOptions": {
    "outDir": "build", # Emplacement des fichiers .js générés
    "module": "esnext",
    "target": "es5", # Syntaxe JS cible (pour adapter le code généré aux navigateurs)
    "lib": ["es6", "dom", "es2016", "es2017"],
    "sourceMap": true, # Carte source ay Type-script original pour débogage des fichiers créés
    "allowJs": false,
    "jsx": "react",
    "declaration": true, # Pour générer le fichier .d.ts qui inclus les types et fonctions exportés
    "moduleResolution": "node",
    "forceConsistentCasingInFileNames": true,
    "noImplicitReturns": true,
    "noImplicitThis": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "suppressImplicitAnyIndexErrors": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  },
  "include": ["src"], # Emplacement(s) des fichiers sources .ts
  "exclude": ["node_modules", "build"] # Dossiers à ne pas prendre en compte lors du build
}
```




