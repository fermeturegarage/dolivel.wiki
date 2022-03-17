# Création d'un module React (NPM)

[Article source](https://www.pluralsight.com/guides/react-typescript-module-create)

## Mise en place du squelette

On initialise le projet avec [npm init](https://docs.npmjs.com/cli/v8/commands/npm-init)
```bash
$ mkdir monprojet
$ cd monprojet
$ npm init
```

On crée le point d'entrée du module `$ nano index.js` -> nom du fichier défini dans `main` de `package.json`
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
```bash
$ npm i -D typescript # -D, --save-dev : Le paquet ne sera installé qu'en développement
```

On crée le fichier de configuration de Type-script `$ nano tsconfig.json`

```json
# tsconfig.json
{
  "compilerOptions": {
    "outDir": "build", # Emplacement des fichiers .js générés
    "module": "esnext",
    "target": "es5", # Type de code JS généré par Type-script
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

### Réorganisation du projet

On crée un dossier `src` puis on y déplace le fichier `index.js` en le renommant `index.ts`
```bash
$ mkdir src
$ mv index.js src/index.ts
```

Ensuite on modifie `$ nano src/index.ts` pour qu'il corresponde aux option de `tsconfig.json`
```typescript
export function testMethod(param: string) {
  return "Hello " + param;
}
```

Enfin on ajoute le script à `$ nano package.json` pour pouvoir exécuter le `build` Type-script
```json
"scripts": {
  "build": "tsc", # Ligne à ajouter dans scripts
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

On peut tester la commande `$ npm run build`, ce qui va créer le dossier `build`

* `build/index.js` - Le fichier compilé
* `build/index.js.map` - La carte source
* `build/index.f.ts` - Les définitions de types

### Mise en place des tests

Utilisation du framework [Jest](https://jestjs.io/docs/getting-started)
```bash
$ npm i -D ts-jest jest @types/jest
$ nano package.json
```
```json
"scripts": {
  "build": "tsc",
  "test": "jest" # On modifie la ligne "test"
},
"jest": { # On ajoute "jest"
  "preset": "ts-jest",
  "testEnvironment": "node"
},
```
```bash
$ mkdir src/__tests__
$ nano src/__tests__/function.spec.ts
```
```typescript
// On importe la méthode "testMethod" et on vérifie que testMethod("World") rend "Hello World"
import { testMethod } from "..";
test("create a new hello", () => {
  expect(testMethod("World")).toBe("Hello World");
});
```

On vérifie si le test fonctionne
```bash
$ npm test
```

### Préparation de la publication

## Ajout de React

### Configuration

### Changement de code

### Tests

## Test du module dans un projet React

# Création rapide de l'espace de travail (résumé)
