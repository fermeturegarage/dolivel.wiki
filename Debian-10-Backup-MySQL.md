# Sauvegarde Mysql sur Debian
## Utilisation de MYSQLDUMP et CRONTAB

On utilise la fonction mysqldump :
```
$ mysqldump -u USER -p'PASSWORD' NOM_BASE | gzip -c > /fichier/destination.sql.gz
```

Exemple :
```
$ mysqldump -u root -p'PASSWORD' fermeturegarage | gzip -c > /home/rsync/mysql/fermeturegarage.`date +\%A`.sql.gz
```

* %A = nom complet du jour en cours
* %B = nom complet du mois en cours
* Utiliser date --help pour plus d'informations

Utiliser crontab pour créer des sauvegardes régulières :
```
crontab -e
0 1 * * * mysqldump journalier
0 0 1 * * mysqldump mensuel
crontab -l pour vérifier
```

## Pour ne pas afficher les PASSWORD dans CRONTAB

Le fichier `.my.cnf` est caché dans le répertoire personnel.
```
$ sudo nano ~/.my.cnf
```

```
[mysqldump]
password=MON_PASSWORD
```

```
$ sudo chmod 600 ~/.my.cnf # Facultatif
```

Il est maintenant possible de démarrer mysqldump sans -p[password].
```
$ mysqldump -u root NOM_BASE | gzip -c > /fichier/destination.sql.gz
```

/!\ Comme CRON démarre en mode root, il faut utiliser --defaults-extra-file pour mysqldump :

(sauf si le fichier ~/.my.cnf à été enregistré en root)
```
0 1 * * * mysqldump --defaults-extra-file=/home/USER/.my.cnf -u root ...
```
