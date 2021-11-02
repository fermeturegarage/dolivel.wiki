# Installation d'un serveur LAMP

Procédure d'installation d'un serveur `Linux` `Apache` `MySQL` `PHP` (LAMP).

L'installation de `phpMyAdmin` peut être remplacée pour l'utilisation d'un outil de gestion BDD.

Toute l'installation doit se faire en mode super-utilisateur (su ou sudo)

## Apache 2

Installation des paquets :
```
$ apt-get update
$ apt-get upgrade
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

## PHP 7.4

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
$ apt upgrade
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

## Configuration d'Apache avec PHP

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

## Configuration des droits de www

Donner le dossier www au groupe www-data :
```
$ chown -R Propriétaire:Groupe Fichier (-R pour récursive)
$ chown -R www-data:www-data /var/www/
```

Changer les accès de www :
```
$ chmod -R 775 /var/www/
```
## Créer un utilisateur pour agir avec les droits root

Création d'un utilisateur :
```
$ adduser NOM_UTILISATEUR
$ usermod -aG sudo NOM_UTILISATEUR
$ su - NOM_UTILISATEUR
```

## Gestion des groupes

Ajouter l'utilisateur au groupe www-data :
```
$ gpasswd -a NOM_UTILISATEUR www-data
```

Vérifier l'appartenance aux groupes :
```
$ groups NOM_UTILISATEUR
```

## MySQL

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

## phpMyAdmin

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