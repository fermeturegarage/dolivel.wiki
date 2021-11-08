# Installation de RSYNC et mise en place d'une sauvegarde
## Installation
```console
$ apt-get install rsync
```

On autorise le lancement de RSYNC :
```console
$ sed -i -e 's/^[#]*\(RSYNC_ENABLE=\).*/\1true/' '/etc/default/rsync'
```

On ajoute un utilisateur rsync, un groupe rsync et on gère les droits :
```console
$ useradd rsync
$ passwd rsync
$ groupadd rsync
$ gpasswd -a rsync rsync
```

On crée le répertoire utilisateur rsync :
```console
$ mkdir /home/rsync
$ chown -R rsync:rsync /home/rsync
$ chmod -R 755 /home/rsync
```

On crée la configuration :
```console
$ nano /etc/rsyncd.conf
```

Configuration mono-utilisateur
```console
uid = rsync
gid = rsync
use chroot = yes
syslog facility = local5
[share_rsync]
  path = /home/rsync/share
  comment = Synchro du répertoire share
  read only = false
```

Voir la documentation pour une configuration différente. Ex : 
```console
read only = no
auth users = user1, user2, rsync
secrets file = /etc/rsyncd.secrets
```

Lancement du serveur de synchronisation RSYNC :
```console
$ service rsync start
$ tail -n 25 /var/log/syslog # Pour vérifier si tout est ok, la ligne suivante doit apparaitre :
$ blabla .... rsyncd[blabla]: rsyncd version 3.0.9 starting, listenig on port 873
```

Pour être certain du démarrage automatique :
```console
$ update-rc.d rsync enable
```

## Utilisation de RSYNC

Pour copier un serveur distant il faut que rsync soit installé sur les 2 serveurs.

Pour intégrer le mot de passe distant, on install sshpass :
```console
$ apt-get install sshpass
```

Utilisation pour copier à partir d'un serveur distant (tout sur la même ligne) :
```console
$ sshpass -p 'MPD'
$ rsync -avz -e 'ssh -p PORT' USER@IP_SERVER:/home/rsync /home/rsync
```

* IP_SERVER = adresse du serveur distant
* PORT = port du serveur distant (si ce n'est pas le port 22 par défaut)
* USER = nom de l'utilisateur à qui on se connecte
* MDP = mot de passe de l'utilisateur distant avec 'ssh -p PORT''
* -a : mode archive qui préserve les données (-r récursive et -l liens symboliques inclus)
* -v : verbeux, affichage pendant l'exécution
* -z : compression pendant transfert, fait travailler d'avantage le processeur
* -e ssh : utilisation du protocole SSH
* --delete : supprime les fichiers sur la cible qui n'existent pas sur la source

Exemples :
```console
$ sudo sshpass -p 'PASSWORD' rsync -av -e 'ssh -p 2412' rsync@111.111.111.111:/var/www/fermeturegarage/clt/devis /home/rsync/

$ sudo sshpass -p 'PASSWORD' rsync -av -e 'ssh -p 2412' debian@111.111.111.111:/var/www/fermeturegarage /home/rsync/
```

## Problème de connexion avec RSYNC

Si on obtient l'erreur `Host key verification failed.`

Il faut essayer de se connecter au serveur distant avec la commande ssh : 
```console
$ ssh -v login@host [-p NUM_PORT]
```

Ensuite se déconnecter `exit` et réessayer Rsync

## Utilisation de CRON

Pour éditer la table cron :
```console
$ crontab -e
$ crontab -l # Pour lister les actions programmées
```

[Tuto CRON bien foutu](https://geekflare.com/fr/crontab-linux-with-real-time-examples-and-tools/)

Chaque ligne contient 6 champs. Les 5 premières déterminent, indiqués par une étoile les moments d'exécution de la tâche décrite au 6ème champ.

Une * indique que la totalité de la prériode est prise en compte :
1. minutes (0-59)
1. heures (0-23)
1. jour du mois (1-31)
1. mois de l'année (1-12)
1. jour de la semaine (0-6, 0 = dimanche)

Il est possible d'y indiquer :
1. une valeur précise
1. une liste ex: 1,3,5
1. un interval ex: 1-5
1. une étoile * pour toute les valeurs
1. une répétition ex: */5 toutes les 5 minutes
