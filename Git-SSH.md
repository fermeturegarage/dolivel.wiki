# Connexion Git avec SSH

Comment se connecter à un serveur distant avec SSH

## Génération des clés SSH

On crée les clés privé et publique sur notre `machine locale` :

```console
$ ssh-keygen
```

Dossier caché des clés SSH :

**Linux** : `/home/[user]/.ssh`

**Windows** : `C:\Usilisateurs\[User]\.ssh`

**id_rsa.pub** : Clé publique à utiliser sur les machines distantes

## Mise en place du SSH sur Git distant

On copie la clé du fichier `id_rsa.pub` obtenu précédemment (machine locale)

Sur la machine distante on se connecte à l'utilisateur qui va être utilisé :

```console
$ cd ~/.ssh
$ nano authorized_keys
On ajoute la clé publique qu'on à copié
```

## Initialisation de Git

On prépare le serveur : 

```console
Dans le dossier du projet (si ce n'est pas déjà fait)
$ git init --bare [nom_projet].git
```

Sur le serveur 

## Remote Git vers serveur distant

On ajoute le serveur distant comme remote

Généralement le nom utilisé est `origin`

```console
Dans le dossier du projet
$ git remote add [nom_remote] ssh://[user]@[host/ip]:[port]/chemin/dossier
$ ssh -v [user]@[host/ip] -p [port]
On répond yes pour autoriser la liaison
```

## Envoyer le projet vers le serveur distant

```console
$ git push [nom_remote] [branche]
```

## Rendre accessible par Apache

Dans le dossier qui devra être affiché : 

```console
$ git init
$ git remote add origin [nom_projet].git
$ git fetch
$ git checkout -t [nom_remote]/[branche]
```

On crée le hook pour automatiser tout ça : 

```bash
$ nano [Projet].git/hooks/post-update

#!/bin/bash
echo "********** mise en production *********"
cd /var/www/html/[Projet]
unset GIT_DIR
git pull [nom_remote] [branche]
```
Alternative a `git pull [nom_remote] [branche]` : 

```bash
git reset --hard [nom_remote] [branche]
# Permet de faire des resets et git push -f sur sa machine locale
```

On s'assure que l'utilisateur à les bons droits : 

```console
$ chmod +x MonProjet.git/hooks/post-update
```
