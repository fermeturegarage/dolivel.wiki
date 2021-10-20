# Installation Node.js

## Pré-requis

* Apache2
* Curl

## Installation Node.js + npm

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
