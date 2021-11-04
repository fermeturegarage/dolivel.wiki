# Procédure d'installation de Dolibarr

## Installation

Récupérer le fichier et le décompresser (ou le récupérer manuellement pour une version plus récente) :
```
$ cd /var/www/html
$ wget http://www.dolibarr.org/files/dolibarr.zip
$ apt install unzip
$ unzip dolibarr.zip
$ mv dolibarr-x.y.z dolibarr
$ rm dolibarr.zip
```

On change les droits :
```
$ chmod -R 755 /var/www/html/dolibarr
$ chown -R www-data:www-data /var/www/html/dolibarr
```

On crée un fichier de configuration vide avec les bons droits :
```
$ touch dolibarr/htdocs/conf/conf.php
$ chmod 400 dolibarr/htdocs/conf/conf.php
$ chown www-data dolibarr/htdocs/conf/conf.php
```

On cré un dossier de stockage des fichiers en dehors de la racine du site :
```
$ mkdir -p /var/lib/dolibarr/documents
$ chown www-data /var/lib/dolibarr/documents
```

Suivre les étapes d'installation sur le serveur.

Verrouiller l'installation et :
```
$ touch /var/lib/dolibarr/documents/install.lock
$ chmod 644 /var/lib/dolibarr/documents/install.lock
$ chown root:root /var/lib/dolibarr/documents/install.lock
```

## Mise à jour

Copier la nouvelle version dans le même dossier que l'ancienne :
```
$ unzip dolibarr.zip
$ cp -r dolibarr-x.y.z/* dolibarr
$ rm -fr dolibarr-x.y.z
```

* Effacer le fichier de verrouillage `install.lock`.
* Suivre la procédure, garder la version proposer et faire les MAJ successives.
* Verrouiller l'installation en re-créant `install.lock`.
