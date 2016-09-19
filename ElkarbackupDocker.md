# Elkarbackup Docker container (work in progress)

## What we want

```sh
docker pull elkarbackup
docker pull elkarbackup:latest
docker pull elkarbackup:1.2.2
docker pull elkarbackup:1.2.2-apache
docker pull elkarbackup:1.2.2-fpm

ENVARS:
-e ELKARBACKUP_DB_HOST=... (defaults to the IP and port of the linked mysql container)
-e ELKARBACKUP_DB_USER=... (defaults to "root")
-e ELKARBACKUP_DB_PASSWORD=... (defaults to the value of the MYSQL_ROOT_PASSWORD environment variable from the linked mysql container)
-e ELKARBACKUP_DB_NAME=... (defaults to "elkarbackup")
```

## What we need: generic installation script

First of all, we need a generic installer to download Elkarbackup and all the dependencies using composer:

- Create an empty container and install the required dependencies

```sh
apt-get update && apt-get install curl tar
```

- Download the latest Elkarbackup release and extract it

```sh
curl -o latest.tar.gz $(curl -s https://api.github.com/repos/elkarbackup/elkarbackup/releases/latest|grep "tarball_url"|cut -d '"' -f 4)
tar xzvf latest.tar.gz && rm latest.tar.gz
```

- Move it to the installation directory

```sh
mv elkarbackup-elkarbackup-* /opt/elkarbackup
```