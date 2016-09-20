# Elkarbackup Docker container (work in progress)

## What we want

```sh
docker pull elkarbackup
docker pull elkarbackup:latest
docker pull elkarbackup:1.2.2
docker pull elkarbackup:1.2.2-apache
docker pull elkarbackup:1.2.2-fpm
...

CONFIGURATION:
- Easy way: copy an external parameters.yml file and use that (db configuration, directories, etc)
- Improve it: using environment variables (specially for database params)

ENVARS:
-e ELKARBACKUP_DB_HOST=... (defaults to the IP and port of the linked mysql container)
-e ELKARBACKUP_DB_USER=... (defaults to "root")
-e ELKARBACKUP_DB_PASSWORD=... (defaults to the value of the MYSQL_ROOT_PASSWORD environment variable from the linked mysql container)
-e ELKARBACKUP_DB_NAME=... (defaults to "elkarbackup")
...
```

## What we need: 
