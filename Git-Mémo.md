# Installation sur Debian
```console
$ sudo apt update && sudo apt upgrade
$ sudo apt install git-all
$ git --version
```

Configuration minimale : 
```console
$ git config --global user.name "Sammy"
$ git config --global user.email "sammy@domain.com"
```

# Utilisation de Git avec Github

## Init / Clone

Initialisation d’un dépôt Git dans un répertoire existant
```console
$ git init
```

Ou Cloner un dépôt existant, cette méthode crée un nouveau dossier (2 méthodes)
```console
$ git clone https://github.com/libgit2/libgit2
$ git clone https://github.com/libgit2/libgit2 nom_de_dossier_différent
```

## Remote

Gère un ensemble de dépôts (« distants ») dont vous suivez les branches.

Liste les `remote` du projet
```console
$ git remote -v
```

Ajoute une connexion à un dépôt distant `Github`
```console
$ git remote add origin https://<identifiant>:<token>@github.com/<nom_compte>/<repository>.git
```






