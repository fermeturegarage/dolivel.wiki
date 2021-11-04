# Utilisation de MySQL par CLI

Source : [buzut.net/maitrisez-mysql-en-cli](https://buzut.net/maitrisez-mysql-en-cli/)

## Connexion

Connexion simple avec `-u` pour le nom d'utilisateur et `-p` pour demander le mpd :
```
$ mysql -u UTILISATEUR -p
$ Enter password:
```

Serveur distant avec `-h` pour le serveur et `-P` pour le port :
```
$ mysql -u UTILISATEUR -p -h localhost -P 3306
```

## Gestion des bases

### Création d'une base de données
```MYSQL
CREATE DATABASE nom_de_la_base;
CREATE DATABASE nom_de_la_base DEFAULT CHARACTER SET utf8mb4;
CREATE DATABASE nom_de_la_base DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Modifier une base
```MYSQL
ALTER DATABASE nom_de_la_base CHARACTER SET character_set_name COLLATE collation_name;
```

### Supprimer une base
```MYSQL
DROP DATABASE nom_de_la_base;
```

### Travailler dans une base
```MYSQL
USE nom_de_la_base;
```

## Gestion des tables

## Gestion des utilisateurs

### Créer un utilisateur
```MYSQL
CREATE USER 'nom_utilisateur'@'localhost' IDENTIFIED BY 'mot_de_passe';
```

### Changer un mot de passe
```MYSQL
SET PASSWORD [FOR 'nom_utilisateur'@'localhost'] = PASSWORD('nouveau_mdp');
```

### Accorder des droits
```MYSQL
SHOW GRANTS FOR 'user'@'host';
GRANT ALL PRIVILEGES ON *.* TO 'nom_utilisateur'@'localhost';
GRANT ALL PRIVILEGES ON nom_de_la_base.* TO 'nom_utilisateur'@'localhost';
```

### Révoquer des droits
```MYSQL
REVOKE DELETE on *.* FROM 'buzut_app'@'localhost';
REVOKE ALL PRIVILEGES on nom_de_la_base.* FROM 'buzut_app'@'localhost';
```

## Gestion des données

## Sélection et affichage

## Fonctions de base

Version du moteur `SELECT VERSION();`

Utilisateur utilisé `SELECT USER();`

### Utiliser une commande depuis le bash
```MYSQL
$ mysql -u [username] -p -e "CREATE DATABASE nom_de_la_base"
```

### Exécuter un fichier SQL
```MYSQL
mysql -u [username] -p ma_base < /home/utilisateur/monfichier.sql
```

### Faire la sauvegarde d'une base

On utilise `mysqldump` : 
```MYSQL
mysqldump -u [username] -p --single-transaction ma_base > /home/utilisateur/monfichier.sql
```
