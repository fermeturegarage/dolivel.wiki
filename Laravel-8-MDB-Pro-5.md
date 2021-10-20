# MBD Pro 5

On installe MBD Pro 5 à l'aide de notre Token :
```
$ npm i git+https://oauth2:TOKEN@git.mdbootstrap.com/mdb/standard/mdb-ui-kit-pro-advanced
$ npm install
```

On ajoute à `ressources/js/app.js` :
```JS
// require('./bootstrap');
import * as mdb from 'mdb-ui-kit'; // La totalité
// import { Input } from 'mdb-ui-kit'; // Librairies au choix
```

On ajoute à `ressources/css/app.css` :
```CSS
@import '~mdb-ui-kit/css/mdb.min.css';
```

On Mix l'ensemble :
```
npm run dev
```
