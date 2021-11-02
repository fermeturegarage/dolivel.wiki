# Installation sur Debian
```
$ sudo apt update && sudo apt upgrade
$ sudo apt install git-all
$ git --version

```

# Utilisation de Git avec Github

## Init / Clone

Initialisation d’un dépôt Git dans un répertoire existant
```
$ git init
```

Ou Cloner un dépôt existant, cette méthode crée un nouveau dossier (2 méthodes)
```
$ git clone https://github.com/libgit2/libgit2
$ git clone https://github.com/libgit2/libgit2 nom_de_dossier_différent
```

## Remote

Gère un ensemble de dépôts (« distants ») dont vous suivez les branches.

Liste les `remote` du projet
```
$ git remote -v
```

Ajoute une connexion à un dépôt distant `Github`
```
$ git remote add origin https://<identifiant>:<token>@github.com/<nom_compte>/<repository>.git
```






