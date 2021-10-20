# Installation de Let's Encrypt

## Ressources

Aller sur le site officiel https://certbot.eff.org/ pour récupérer la procédure d'installation la plus récente.

## Installation de snapd

```
$ sudo apt update
$ sudo apt install snapd
$ sudo snap install core
```

## Installation de Let's Encrypt
```
$ sudo snap install --classic certbot
$ sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

Si on veut que Certbot configure Apache automatiquement :
```
$ sudo certbot –apache
```

* Indiquer son e-mail de contact
* Accepter les CGV
* Refuser l'uilisation de l'email
* Choisir les domaines à configurer (laisser vide pour tous)

Si on veut uniquement obtenir les certificats :
```
$ sudo certbot certonly --apache
```

Le renouvellement automatique cron est pré-installé, on peut tester :
```
$ sudo certbot renew --dry-run
```

La commande de renouvellement certbot est installée dans l'un des emplacements suivants :
```
$ /etc/crontab/
$ /etc/cron.*/*
$ systemctl list-timers
```

Vérifier la prise en charge du certificat sur les domaines.

## Renouvellement

Pour renouveler manuellement les certificats :
```
$ sudo certbot renew
```
