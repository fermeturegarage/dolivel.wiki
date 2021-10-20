# Installation de Docker
## Récupération d'une image

Recherche d'une image :
```
$ # Pour l'exemple on va chercher Debian avec note max
$ docker search –filter stars=10 debian
```

Installation d'une image (pull) :
```
$ apt-get update
$ apt-get upgrade
$ docker pull debian # Toujours pour une installation de Debian
```
Possibilité d'utiliser "docker load" pour importer un fichier .tar.gz

Liste des containers :
```
$ docker images
```

## Création d'une image Dockerfile

Création d'un fichier nomé Dockerfile (sans extension) dans dossier au choix

Écritures pour configuration de ce fichier :
```
# OS :
FROM debian:Buster # Version de Debian (Bullseye pour le 14/08/2021)
# Métadonées de l'image :
LABEL version="1.0" maintainer="Thomas Savournin <thomas@fermeturegarage.com>"
# Variables temporaires :
ARG APT_FLAGS="-q -y"
ARG DOCUMENTROOT="/var/www/html"
# APACHE :
RUN apt-get update -y && \
	apt-get install ${APT_FLAGS} apache2 apache2-doc
# PHP :
RUN apt-get install ${APT_FLAGS} php php-{common,bcmath,bz2,intl,gd,mbstring,mysql,zip,cli,fpm,json,pdo,mbstring,curl,xml,imagick,tidy,xmlrpc,dev,imap,opcache,soap} && \
	apt-get autoclean -y
EXPOSE 80 # Ouverture du port http
WORKDIR &{DOCUMENTROOT} # Répertoire de travail
ENTRYPOINT apache2ctl -D FOREGROUND
```

## Construction et execution de l'image

On construit une image depuis Dockerfile :
```
$ docker build -t <IMAGE_NAME> .
```

On exécute l'image personnalisée :
```
$ docker run -d --name <CONTAINER_NAME>_c -p 8080:80 <IMAGE_NAME>
```

On visite la page exemple http://localhost:8080/

## Supprimer les images

Pour faire le vide :
```
$ sudo docker rmi -f $(sudo docker images -q)
```

### Installation Git-Hub
```
$ apt update && apt upgrade
$ apt install -y git
```
