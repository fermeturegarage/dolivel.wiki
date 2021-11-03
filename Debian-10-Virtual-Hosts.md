# Gestion des Virtual Hosts sur Debian 10

Le vhost par defaut redirige tout ce qui vient du port 80 vers `/var/www/html`.

## Nouveau domaine ou sous-domaine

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

## Gestion des ports SSL

Voir la documentation Let's Encrypt qui va générer les Vhosts SSL pendant la procédure d'installation.

/!\ Attention de **bien attendre la disponibilité DNS des redirections** avant de démarrer la configuration.

[Wiki Debian 10 Let's Encrypt](Debian-10-Let's-Encrypt)
