# Connexion Git avec SSH

Comment se connecter à un serveur distant avec SSH

## Génération des clés SSH

On crée les clés privé et publique sur notre `machine locale` :

```console
$ ssh-keygen
```

Dossier caché des clés SSH :

**Linus** : `/home/[user]/.ssh`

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

Il faut que Git soit initialisé sur la machine locale et sur le serveur distant :

```console
Dans le dossier du projet (si ce n'est pas déjà fait)
$ git init
```

## Remote Git vers serveur distant

On ajoute le serveur distant comme remote

Généralement le nom utilisé est `origin`

```console
Dans le dossier du projet
$ git remote add [nom_remote] ssh://[user]@[host/ip]:[port]/chemin/dossier
```

## Envoyer le projet vers le serveur distant

```console
$ git push [nom_remote] [branche]
```

## Se placer dans la bonne branche

Pour que le dossier affiche les fichiers de la branche voulue :

```console
$ git checkout [branche]
```
