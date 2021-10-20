# Installation PHP 5.6 sur Debian 10

L'installation de PHP 5.6 sur Debian 10 demande quelques manipulations :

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
