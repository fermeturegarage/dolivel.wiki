# Configuration Serveur Debian 10



## Sécurité
### Mises à jour

Mise à jour de la liste des paquets et des paquets :
```
$ cat /etc/debian_version
$ apt-get update
$ apt-get upgrade
```

Si l'on souhaite faire une mise à jour majeure du système :
```
$ nano etc/apt/sources.list
$ deb http://ftp.fr.debian.org/debian/ stable main contrib # Miroir source
$ apt-get update
$ apt-get dist-upgrade
```

### Changer le port d'écoute du service SSH
```
$ nano /etc/ssh/sshd_config
```

Dé-commenter la ligne suivante et changer le numéro de port (max 65535) :
```
#Port 22
```

Redémarrer le service :
```
$ /etc/init.d/ssh restart
```

### Changer le mot de passe root
```
$ passwd root
```

### Créer un utilisateur pour agir avec les droits root

Création d'un utilisateur :
```
$ adduser NOM_UTILISATEUR
$ usermod -aG sudo NOM_UTILISATEUR
$ su - NOM_UTILISATEUR
```

### Installation de Fail2ban
```
$ apt-get install fail2ban
```

Copie du fichier de config au cas ou :
```
$ cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup
```

Configuration :
```
ignoreip = 127.0.0.1 127.0.0.2 # Liste blanche
findtime = 10m # Recherche d'anomalies dans les logs (ne pas mettre plus d'1h)
bantime = 6h # Durée d'un banissement
maxretry = 5 # Essais avant banissement
```
```
$ nano /etc/fail2ban/jail.conf
```

Redémarrage du service :
```
/etc/init.d/fail2ban restart
```

### Configuration du pare-feu :

A voir avec iptables ? Je n'ai pas fait.



## Installation LAMP

### Apache 2

Installation des paquets :
```
$ apt-get install apache2 apache2-doc
```

Aller sur l'adresse ip du serveur pour vérifier si la page d'infos Apache2 s'affiche.

On peut aussi vérifier avec la commande suivante si "active (running)" apparait :
```
$ service apache2 status
```

La procédure Apache peut se gérer comme suit :
```
$ service apache2 start => permet de démarrer le service
$ service apache2 stop => permet d’arrêter le service
$ service apache2 restart => permet de relancer ou recharger le service
```

### PHP 7.4

Télécharger la clé CPG :
```
$ apt -y install lsb-release apt-transport-https ca-certificates
$ wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
```

Ajouter le dépôt PPA :
```
$ echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
```

Installation des paquets :
```
$ apt update
$ apt -y install php7.4
```

Pour vérifier l'installation :
```
$ php -v
```

Installation du module Apache pour PHP :
```
$ apt install libapache2-mod-php7.4
```

Installation des extensions suivant les besoins :
```
$ apt-get install php7.4-{common,bcmath,bz2,intl,gd,mbstring,mysql,zip,cli,fpm,json,pdo,mbstring,curl,xml,imagick,tidy,xmlrpc,dev,imap,opcache,soap} -y
```

Activer mod_rewrite d'apache2 :
```
$ a2enmod rewrite
$ service apache2 restart
```

### Configuration d'Apache avec PHP

Suivre les indications en fin d'installation des extensions :
```
$ a2enmod proxy_fogi setenvif
$ a2enconf php7.4-fpm
```

Alternative : `a2enmod php7.4`

Redémarrer le service Apache :
```
$ service apache2 restart
```

Identification des versions présentes :
```
$ ls -lrt /etc/php
```

Vérification de l'installation php :
```
$ apt-cache policy php7.4
```

On modifie des variables de php :
```
$ nano /etc/php/7.4/apache2/php.ini
$ upload_max_filesize = 6M
$ date.timezone = Europe/Paris
```

### Configuration des droits de www

Donner le dossier www au groupe www-data :
```
$ chown -R Propriétaire:Groupe Fichier (-R pour récursive)
$ chown -R www-data:www-data /var/www/
```

Changer les accès de www :
```
$ chmod -R 775 /var/www/
```

### Gestion des groupes

Ajouter l'utilisateur au groupe www-data :
```
$ gpasswd -a NOM_UTILISATEUR www-data
```

Vérifier l'appartenance aux groupes :
```
$ groups NOM_UTILISATEUR
```

### MySQL

Pas utile pour ce projet, la BDD est décentralisée.

On met à jour les paquets :
```
$ sudo apt update
$ sudo apt upgrade
```

On configure l'installation MySQL PPA :

**/!\ vérifier la version actuelle sur https://dev.mysql.com/downloads/repo/apt/ /!\**
```
$ wget http://repo.mysql.com/mysql-apt-config_0.8.13-1_all.deb
$ sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb
```

* Sur l'écran de configuration, choisir la version MySQL que l'on souhaite installer.

Si jamais on souhaite modifier les infos avant installation :
```
$ sudo dpkg-reconfigure mysql-apt-config
```

Installation de MySQL sur Debian 10 :
```
$ sudo apt update
$ sudo apt install mysql-server
```

* Indiquer un mot de passe root.
* Valider le mot de passe.

On sécurise l'installation :
```
$ sudo systemctl restart mysql.service
$ sudo mysql_secure_installation
```

* changer le mot de passe MySQL de l’administrateur root
* supprimer les utilisateurs anonymes
* désactiver l’accès distant à l’utilisateur root
* supprimer la base de données de test

Connexion à MySQL pour tester :
```
$ mysql -u root -p
```

### phpMyAdmin

Vérifier la dernière version de PhpMyadmin sur https://www.phpmyadmin.net/downloads/ 

Télécharger et décompresser le paquet tar.gz :
```
$ wget https://files.phpmyadmin.net/phpMyAdmin/5.0.4/phpMyAdmin-5.0.4-all-languages.tar.gz
$ tar xvf phpMyAdmin-5.0.4-all-languages.tar.gz
```

Déplacer le dossier dans le répertoire /user/share :
```
$ mv phpMyAdmin-5.0.4-all-languages /usr/share/phpmyadmin
```

Donner les droits du dossier à l’utilisateur www-data du service apache :
```
$ chown -R www-data:www-data /usr/share/phpmyadmin
```

Créer un dossier temporaire pour phpmyadmin :
```
$ mkdir -p /var/lib/phpmyadmin/tmp
$ chown www-data:www-data /var/lib/phpmyadmin/tmp
```

Installer les paquets additionnels d'apache pour phpmyadmin :
```
$ apt-get install -y php7.3-common php7.3-mysql php7.3-gd php7.3-imap php7.3-json php7.3-curl php7.3-zip php7.3-xml php7.3-mbstring php7.3-bz2 php7.3-intl php7.3-gmp
```

Redémarrer le service apache :
```
$ systemctl restart apache2
```

Créer le fichier de configuration pour accéder à la page web de phpmyadmin :
```
$ vi /etc/apache2/conf-available/phpmyadmin.conf 
```

Coller la configuration suivante :
```
# phpMyAdmin default Apache configuration
Alias /phpmyadmin /usr/share/phpmyadmin
<Directory /usr/share/phpmyadmin>
  Options SymLinksIfOwnerMatch
  DirectoryIndex index.php
  <IfModule mod_php5.c>
    <IfModule mod_mime.c>
      AddType application/x-httpd-php .php
    </IfModule>
    <FilesMatch ".+\.php$">
      SetHandler application/x-httpd-php
    </FilesMatch>
    php_value include_path .
    php_admin_value upload_tmp_dir /var/lib/phpmyadmin/tmp
    php_admin_value open_basedir /usr/share/phpmyadmin/:/etc/phpmyadmin/:/var/lib/phpmyadmin/:/usr/share/php/php-gettext/:/usr/share/php/php-php-gettext/:/usr/share/javascript/:/usr/share/php/tcpdf/:/usr/share/doc/phpmyadmin/:/usr/share/php/phpseclib/
    php_admin_value mbstring.func_overload 0
  </IfModule>
  <IfModule mod_php.c>
    <IfModule mod_mime.c>
      AddType application/x-httpd-php .php
    </IfModule>
    <FilesMatch ".+\.php$">
      SetHandler application/x-httpd-php
    </FilesMatch>
    php_value include_path .
    php_admin_value upload_tmp_dir /var/lib/phpmyadmin/tmp
    php_admin_value open_basedir /usr/share/phpmyadmin/:/etc/phpmyadmin/:/var/lib/phpmyadmin/:/usr/share/php/php-gettext/:/usr/share/php/php-php-gettext/:/usr/share/javascript/:/usr/share/php/tcpdf/:/usr/share/doc/phpmyadmin/:/usr/share/php/phpseclib/
    php_admin_value mbstring.func_overload 0
  </IfModule>
</Directory>

# Disallow web access to directories that don't need it
<Directory /usr/share/phpmyadmin/templates>
  Require all denied
</Directory>
<Directory /usr/share/phpmyadmin/libraries>
  Require all denied
</Directory>
<Directory /usr/share/phpmyadmin/setup/lib>
  Require all denied
</Directory>
```

Activer le fichier :
```
$ a2enconf phpmyadmin.conf
$ systemctl restart apache2
```

Création du fichier de configuration de phpmysql :
```
$ cp /usr/share/phpmyadmin/config.sample.inc.php /usr/share/phpmyadmin/config.inc.php
$ chown www-data:www-data /usr/share/phpmyadmin/config.inc.php
$ nano /usr/share/phpmyadmin/config.inc.php
```

Modifier le fichier :

Voir documentation au besoin.



## Gestion des Virtual Hosts sur Debian 10

Le vhost par defaut redirige tout ce qui vient du port 80 vers `/var/www/html`.

### Nouveau domaine ou sous-domaine

Nous allons utiliser "/var/www/" au lieu de "/var/www/html".

Créer un fichier de configuration :
```
$ nano /etc/apache2/sites-available/example.com.conf
```

On y ajoute les informations suivantes :
```
<VirtualHost *:80>
  ServerName example.com
  ServerAlias www.example.com
  ServerAdmin webmaster@example.com
  DocumentRoot /var/www/example.com/public_html
  
  <Directory /var/www/example.com/public_html>
    Options -Indexes +FollowSymLinks
    AllowOverride All
  </Directory>
  
  ErrorLog ${APACHE_LOG_DIR}/example.com-error.log
  CustomLog ${APACHE_LOG_DIR}/example.com-access.log combined
</VirtualHost>
```

* ServerName : Le domain qui correspond à cette configuration.
* ServerAlias : Tous les autres domaines ou sous-domaines qui doivent également correspondre avec ce vhost (généralement le sous-domaine www).
* ServerAdmin : E-mail de l'administrateur qui devra recevoir un email en cas d'erreur.
* DocumentRoot : Dossier vers lequel pointer.
* Directory -> Options : Configuration pour un dossier spécifique (au minimum le même que le DocumentRoot).
  * -Indexes : Empèche les listings.
  * FollowSymLinks : Apache utilise les liens symboliques quand actif.
* AllowOverride : Spécifie quelles directives du fichier .htaccess peuvent remplacer les directives de configuration.
* ErrorLog, CustomLog : Spécifie l'emplacement des fichiers logs.

Pour activer une configuration :
```
$ a2ensite example.com
$ apachectl configtest # Pour tester
$ systemctl restart apache2
$ # a2dissite example.com pour désactiver un site
```



## Installation Let's Encrypt

### Ressources

Aller sur le site officiel https://certbot.eff.org/ pour récupérer la procédure d'installation la plus récente.

### Installation de snapd

```
$ sudo apt update
$ sudo apt install snapd
$ sudo snap install core
```

### Installation de Let's Encrypt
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

### Renouvellement

Pour renouveler manuellement les certificats :
```
$ sudo certbot renew
```



## Installation Dolibarr

### Installation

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
$ chmod 600 dolibarr/htdocs/conf/conf.php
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

### Mise à jour

Copier la nouvelle version dans le même dossier que l'ancienne :
```
$ unzip dolibarr.zip
$ cp -r dolibarr-x.y.z/* dolibarr
$ rm -fr dolibarr-x.y.z
```

* Effacer le fichier de verrouillage `install.lock`.
* Suivre la procédure, garder la version proposer et faire les MAJ successives.
* Verrouiller l'installation en re-créant `install.lock`.



## Installation Node.js

### Pré-requis

* Apache2
* Curl

### Installation Node.js + npm

On télécharge les sources et on installe

setup_6.x => peut être supérieur

```
$ curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh
$ sudo bash nodesource_setup.sh
$ sudo apt-get install nodejs npm
$ sudo apt-get install build-essential
```

ou

```
$ sudo curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -
$ sudo apt-get install -y nodejs npm
$ sudo apt-get install build-essential
```

Installation PM2 (à voir)
```
$ sudo npm install -g pm2
$ sudo pm2 start test.js
```

Configuration Apache
```
$ sudo a2enmod proxy
$ sudo a2enmod proxy_http
$ sudo service apache2 restart
```

On crée un Vhost pour accéder au serveur Node.js
```
<VirtualHost *:80>
  ServerName example.com
  ProxyRequests Off
  ProxyPreserveHost On
  ProxyVia Full
  <Proxy *>
    Require all granted
  </Proxy>
  <Location /nodejs>
    ProxyPass http://127.0.0.1:8080
    ProxyPassReverse http://127.0.0.1:8080
  </Location>
</VirtualHost>
```



## Installation Vue.js
### Espace de développement

On installe Vue-cli, un outil de création de projet Vue-JS
```
$ npm install -g @vue/cli
```

### Création d'un projet

Création d'un projet dans le dossier courant
```
$ vue create mon-projet
$ cd mon-projet
$ npm install
```

Lancement du projet en mode développement sur le port 8080 (toujours en étant situé dans le dossier du projet)
```
$ npm run serve
```

### Création d'un projet Webpack

Création d'un projet dans le dossier courant
```
$ vue init webpack mon-projet
  This will install Vue 2.x version of the template.
  For Vue 1.x use: vue init webpack#1.0 pierre
  ? Project name pierre
  ? Project description A Vue.js project
  ? Author pierre <pierrefay@myemail.com>
  ? Vue build standalone
  ? Install vue-router? No
  ? Use ESLint to lint your code? No
  ? Pick an ESLint preset Standard
  ? Setup unit tests with Karma + Mocha? No
  ? Setup e2e tests with Nightwatch? No
$ cd mon-projet
$ npm install
$ npm run dev # Pour lancer le serveur de développement
$ npm run build # Pour compiler le projet (dossier dist/ créé)
```

Ajouter dans le fichier `build/webpack.dev.conf.js` dans la section `devServer: {`
```
allowedHosts: [
  'mon-projet.com',
  'www.mon-projet.com',
],
```



## Installation PHP 5.6 sur Debian 10
```
$ sudo apt update
$ sudo apt upgrade

$ sudo apt install ca-certificates apt-transport-https lsb-release

$ wget -q https://packages.sury.org/php/apt.gpg -O- | sudo apt-key add -

$ echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list

$ sudo apt update
$ sudo apt install php5.6

$ sudo apt install php5.6-cli php5.6-common php5.6-curl php5.6-mbstring php5.6-mysql php5.6-xml
```

ou

```
$ sudo apt-get install php5.6-{common,bcmath,bz2,intl,gd,mbstring,mysql,zip,cli,fpm,json,pdo,mbstring,curl,xml,imagick,tidy,xmlrpc,dev,imap,opcache,soap} -y
```



## Installation de RSYNC et mise en place d'une sauvegarde
### Installation
```
$ apt-get install rsync
```

On autorise le lancement de RSYNC :
```
$ sed -i -e 's/^[#]*\(RSYNC_ENABLE=\).*/\1true/' '/etc/default/rsync'
```

On ajoute un utilisateur rsync, un groupe rsync et on gère les droits :
```
$ useradd rsync
$ passwd rsync
$ groupadd rsync
$ gpasswd -a rsync rsync
```

On crée le répertoire utilisateur rsync :
```
$ mkdir /home/rsync
$ chown -R rsync:rsync /home/rsync
$ chmod -R 755 /home/rsync
```

On crée la configuration :
```
$ nano /etc/rsyncd.conf
```

# Configuration mono-utilisateur
```
uid = rsync
gid = rsync
use chroot = yes
syslog facility = local5
[share_rsync]
  path = /home/rsync/share
  comment = Synchro du répertoire share
  read only = false
```

Voir la documentation pour une configuration différente.

Lancement du serveur de synchronisation RSYNC :
```
$ service rsync start
$ tail -n 25 /var/log/syslog # Pour vérifier si tout est ok, la ligne suivante doit apparaitre :
$ blabla .... rsyncd[blabla]: rsyncd version 3.0.9 starting, listenig on port 873
```

Pour être certain du démarrage automatique :
```
$ update-rc.d rsync enable
```

### Utilisation de RSYNC

Pour copier un serveur distant il faut que rsync soit installé sur les 2 serveurs.

Pour intégrer le mot de passe distant, on install sshpass :
```
$ apt-get install sshpass
```

Utilisation pour copier à partir d'un serveur distant (tout sur la même ligne) :
```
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
```
$ sudo sshpass -p 'PASSWORD' rsync -av -e 'ssh -p 2412' rsync@135.125.182.179:/var/www/fermeturegarage/client/devis /home/rsync/

$ sudo sshpass -p 'PASSWORD' rsync -av -e 'ssh -p 2412' debian@135.125.182.179:/var/www/fermeturegarage /home/rsync/
```

### Utilisation de CRON

Pour éditer la table cron :
```
$ crontab -e
$ crontab -l # Pour lister les actions programmées
```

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



## Sauvegarde Mysql sur Debian
### Utilisation de MYSQLDUMP et CRONTAB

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

### Pour ne pas afficher les PASSWORD dans CRONTAB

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
```
0 1 * * * mysqldump --defaults-extra-file=/home/USER/.my.cnf -u root ...
```



## Installation de Docker
### Récupération d'une image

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

### Création d'une image Dockerfile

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

### Construction et execution de l'image

On construit une image depuis Dockerfile :
```
$ docker build -t <IMAGE_NAME> .
```

On exécute l'image personnalisée :
```
$ docker run -d --name <CONTAINER_NAME>_c -p 8080:80 <IMAGE_NAME>
```

On visite la page exemple http://localhost:8080/

### Supprimer les images

Pour faire le vide :
```
$ sudo docker rmi -f $(sudo docker images -q)
```

### Installation Git-Hub
```
$ apt update && apt upgrade
$ apt install -y git
```



## Installation de Portainer
### Installation

On installe Portainer en 2 commandes :
```
$ docker volume create portainer_data
$ docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```

On se rend sur la page http://localhost:9000/

Création d'un compte

Connexion en serveur local
