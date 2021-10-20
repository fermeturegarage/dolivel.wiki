# Installation de Portainer
## Installation

On installe Portainer en 2 commandes :
```
$ docker volume create portainer_data
$ docker run -d -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```

On se rend sur la page http://localhost:9000/

Création d'un compte

Connexion en serveur local
