# GIT Remote Serveur sans `--bare`

## Prérequis
Connexion SSH configurée entre ordi et serveur, Git installé sur les 2

⚠️ **Il vaut mieux utiliser un [dépôt intermédiaire](Git-SSH#mise-en-place-du-ssh-sur-git-distant) `--bare` pour automatiser un déploiement sur serveur distant !** ⚠️ 

Les tests ci-dessous ne sont pas du tout propres !!! 🤣 

## Configuration
### Sur le serveur (configuration) :
```bash
$ mkdir /chemin/nom_projet
$ cd /chemin/nom_projet
$ git init
$ git config receive.denyCurrentBranch ignore

# Gestion des hooks ... CA MARCHE PAS LES HOOKS ... 😭 
$ cp .git/hooks/post-update.sample  .git/hooks/post-update
$ chmod +x .git/hooks/post-update
$ nano .git/hooks/post-update

# On efface les exemples, on ajoute le code ci-après et on sauvegarde
unset GIT_DIR # Je sais pas trop à quoi ça sert ...
cd /chemin/nom_projet
git checkout nom_branche
git reset --hard
```

### Sur l'ordi (configuration) :
```bash
$ ssh -v nom_utilisateur@ip_ou_host_du_serveur -p port_ssh # Si jamais fait
$ git remote add nom_remote ssh://nom_utilisateur@ip_ou_host_du_serveur:port_ssh/chemin/nom_projet
$ git push nom_remote nom_branche
```

### Sur le serveur (configuration) :
```bash
$ git checkout nom_branche
```

## Utilisation :
Sur l'ordi `$ git push nom_remote nom_branche`

Sur le serveur `$ git reset --hard`

## Explications détaillées
### Sur le serveur :
On crée le dossier qui recevra notre projet git et pourra l'afficher
```console
$ mkdir /chemin/nom_projet
$ cd /chemin/nom_projet
$ git init
```

### Sur l'ordi :
Si jamais fait avec le serveur on initialise une connexion ssh (-p port ssh facultatif) :
```console
$ ssh -v nom_utilisateur@ip_ou_host_du_serveur -p port_ssh
```

On crée la remote et on push la branche voulue :
```console
$ git remote add nom_remote ssh://nom_utilisateur@ip_ou_host_du_serveur:port_ssh/chemin/nom_projet
$ git push nom_remote nom_branche
```

Si tous se passe bien, le git du serveur contient la branche !

### Sur le serveur :
Rien ? normal tout est dans le git mais le HEAD ne pointe pas la branche :
```console
$ git checkout nom_branche
```

Et si on veut push depuis notre ordi (c'est le but ici) :
```console
$ git config receive.denyCurrentBranch ignore
```
Sinon on aura une erreur qui empèche de push sur un git avec répertoire de travail (non --bare)

Dernière chose, après un push les fichiers sur le serveur ne seront pas mis à jour
Il faut faire un `git reset --hard` à chaque fois, pour automatiser ça on utilise les hooks git :
```console
$ cp .git/hooks/post-update.sample  .git/hooks/post-update
$ chmod +x .git/hooks/post-update
$ nano .git/hooks/post-update
```

On efface les exemples, on ajoute le code ci-après et on sauvegarde :
```bash
unset GIT_DIR
cd /chemin/nom_projet
git reset --hard
```

TOUT EST OK ! PLUS BESOIN D'ALLER SUR LE SERVEUR !!!

### Uniquement sur l'ordi à partir de maintenant :
NORMALEMENT à partir de maintenant il suffit de faire des `git push nom_remote nom_branche`

