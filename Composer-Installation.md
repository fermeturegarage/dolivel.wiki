# Composer sur Debian 10

## Installation

```
$ apt update
$ apt install wget php-cli php-zip unzip

$ wget -O composer-setup.php https://getcomposer.org/installer
$ php composer-setup.php --install-dir=/usr/local/bin –-filename=composer

$ composer self-update
$ composer -v
```
