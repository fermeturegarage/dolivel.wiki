# Sécurisation d'un serveur Debian

Étapes importantes pour sécuriser un Serveur Debian

* Port SSH
* Droits Root
* Fail2ban
* Pare-feu

## Mises à jour

Mise à jour de la liste des paquets et des paquets :
```console
$ cat /etc/debian_version
$ apt-get update && apt-get upgrade && apt-get dist-upgrade
```

Si l'on souhaite faire une mise à jour majeure du système :
```console
$ nano /etc/apt/sources.list
$ deb http://ftp.fr.debian.org/debian/ stable main contrib # Miroir source
$ apt-get update
$ apt-get dist-upgrade
```

## Changer le port d'écoute du service SSH
```console
$ nano /etc/ssh/sshd_config
```

Dé-commenter la ligne suivante et changer le numéro de port (max 65535) :
```
#Port 22
```

Redémarrer le service :
```console
$ /etc/init.d/ssh restart
```

## Changer le mot de passe root
```console
$ passwd root
```

## Créer un utilisateur pour agir avec les droits root

Création d'un utilisateur :
```console
$ adduser NOM_UTILISATEUR
$ usermod -aG sudo NOM_UTILISATEUR
$ su - NOM_UTILISATEUR
```

## Installation de Fail2ban
```console
$ apt-get install fail2ban
```

Copie du fichier de config au cas ou :
```console
$ cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup
```

Configuration :
```console
ignoreip = 127.0.0.1 127.0.0.2 # Liste blanche
findtime = 10m # Recherche d'anomalies dans les logs (ne pas mettre plus d'1h)
bantime = 6h # Durée d'un banissement
maxretry = 5 # Essais avant banissement
```
```console
$ nano /etc/fail2ban/jail.conf
```

Redémarrage du service :
```console
$ /etc/init.d/fail2ban restart
```

## Configuration du pare-feu :

A voir avec iptables ? Je n'ai pas fait.