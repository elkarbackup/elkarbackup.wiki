For non-debian based Linux distributions, follow these instructions:

Dependencies: php, php-cli, php-mysql, rsnapshot, mysql-server, acl, bzip2

```
wget https://github.com/elkarbackup/elkarbackup/archive/v1.2.1.tar.gz
tar xzvf v1.2.1.tar.gz
sudo mv elkarbackup-1.2.1/ /opt/elkarbackup
```

```
sudo cd /opt/elkarbackup
sudo ./bootstrap.sh
```

