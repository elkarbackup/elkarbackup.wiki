For non-debian based Linux distributions, follow these instructions:

First of all, install the required dependencies: apache2, php, php-cli, php-mysql, libssh2-php, rsnapshot, mysql-server, acl, bzip2

Download and extract the tarball:
```
wget https://github.com/elkarbackup/elkarbackup/archive/v1.2.1.tar.gz
tar xzvf v1.2.1.tar.gz
sudo mv elkarbackup-1.2.1/ /opt/elkarbackup
```

Add a new user *elkarbackup*:

```
adduser --system --home /opt/elkarbackup/data --shell /bin/bash --group elkarbackup
```


Run the bootstrap script:
```
sudo cd /opt/elkarbackup
sudo ./bootstrap.sh
```

