In other languages:

<table>
    <tr>
        <td>Euskara</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Instalazioa">Instalazioa</a></td>
    </tr>
    <tr>
        <td>Castellano</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Instalación">Instalación</a></td>
    </tr>
</table>

***
### Supported systems

1. GNU/Linux
 1. [Debian Jessie 8.0](https://github.com/elkarbackup/elkarbackup/wiki/Installation#debian-jessie-80)
 2. [Debian Wheezy 7.0](https://github.com/elkarbackup/elkarbackup/wiki/Installation#debian-wheezy-70)
 3. [Ubuntu 14.04](https://github.com/elkarbackup/elkarbackup/wiki/Installation#ubuntu-1404-lts)
 4. [Ubuntu 16.04](https://github.com/elkarbackup/elkarbackup/wiki/Installation#ubuntu-1604-lts)
 5. [Fedora 24](https://github.com/elkarbackup/elkarbackup/wiki/Installation#fedora-24)
 6. [CentOS 7](https://github.com/elkarbackup/elkarbackup/wiki/Installation#centos-7)
3. FreeBSD
 1. [FreeNAS](https://github.com/elkarbackup/elkarbackup/wiki/Installation#freenas)

[After the installation](https://github.com/elkarbackup/elkarbackup/wiki/Installation#after-the-installation)

***

### Debian Jessie (8.0)

#### 1. Install these recommended packages:

```sh
apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2
```
Note: remember MySQL admin password!

#### 2. Add package repository key:

```sh
wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -
```

#### 3. Add elkarbackup repositories:

```sh
echo "deb http://elkarbackup.org/apt/debian main" > /etc/apt/sources.list.d/elkarbackup.list
```
And update package index files:
    
```sh
apt-get update
```

#### 4. Install Elkarbackup:

```sh
apt-get install elkarbackup rsnapshot
```

***

### Debian Wheezy (7.0) 
#### 1. Install these recommended packages:

```sh
apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2
```
Note: remember MySQL admin password!

#### 2. Add package repository key:

```sh
wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -
```

#### 3. Add this line to your `/etc/apt/sources.list` file:

```sh
deb http://elkarbackup.org/apt/debian wheezy main
```
And update package index files:
    
```sh
apt-get update
```

#### 4. Install Elkarbackup:

```sh
apt-get install elkarbackup
```

### Ubuntu 14.04 LTS

#### 1. Install these recommended packages:

```sh
apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2
```
Note: remember MySQL admin password!

#### 2. Add package repository key:

```sh
wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -
```

#### 3. Add this line to your `/etc/apt/sources.list` file:

```sh
deb http://elkarbackup.org/apt/ubuntu trusty main
```
And update package index files:
    
```sh
apt-get update
```

#### 4. Install Elkarbackup:

```sh
apt-get install elkarbackup
```

### Ubuntu 16.04 LTS

#### 1. Install these recommended packages:

```sh
apt-get install debconf php php-cli rsnapshot apache2 mysql-server php-mysql acl bzip2 php-xml libapache2-mod-php libapache2-mod-php7.0 libssh2-1 mysql-client php-ssh2
```
Note: remember MySQL admin password!
Note: should you have any problem with apt locking issues, have a look at this documented bug in Ubuntu 16.04 and how to solve it (https://github.com/boxcutter/ubuntu/issues/73#issuecomment-231679733)

#### 2. Add package repository key:

```sh
wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -
```

#### 3. Add the elkarbackup repo:

```sh
echo "deb http://elkarbackup.org/apt/ubuntu xenial main" > /etc/apt/sources.list.d/elkarbackup.list
```
And update package index files:
    
```sh
apt-get update
```

#### 4. Install Elkarbackup:

```sh
apt-get install elkarbackup
```

### Fedora 24

#### 1. Install these required packages:

```sh
$ dnf install httpd php mariadb-server rsnapshot zip php-mysql php-xml php-process
```

#### 2. Configure MySQL root password:

```sh
$ systemctl start mariadb
$ mysql_secure_installation
```

#### 3. Configure PHP Timezone

```sh
$ sed -i "s/;date.timezone =.*/date.timezone = Europe\/London/g" /etc/php.ini
```

#### 4. Run ElkarBackup installer:

```sh
$ bash -c "$(curl -s https://gist.githubusercontent.com/xezpeleta/c5a5fe960b39cfab29e935dd381a4ab2/raw/eb-installer.sh)"

# Optional: set it to start automatically at boot time
$ systemctl enable mariadb
$ systemctl enable httpd.service
```

### CentOS 7

#### 1. Enable REMI repository (PHP 5.6 or higer required)

CentOS 7 provides PHP 5.4, so we need to upgrade it to PHP 5.6 or PHP7

```sh
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
yum install yum-utils
yum-config-manager --enable remi-php56
```
More info: http://rpms.remirepo.net/wizard/

#### 2. Install the required packages:

```sh
$ yum install bzip2 httpd mariadb-server rsnapshot zip php php-mysql php-xml php-process

# Start apache and mysql server
$ systemctl start httpd
$ systemctl start mariadb
```

#### 3. Configure MySQL root password:

```sh
$ mysql_secure_installation
```

#### 4. Configure PHP Timezone

```sh
$ sed -i "s/;date.timezone =.*/date.timezone = Europe\/London/g" /etc/php.ini
```

#### 5. Run ElkarBackup installer:

```sh
$ bash -c "$(curl -s https://gist.githubusercontent.com/xezpeleta/c5a5fe960b39cfab29e935dd381a4ab2/raw/eb-installer.sh)"

# Optional: set it to start automatically at boot time
$ systemctl enable mariadb
$ systemctl enable httpd.service
```


### FreeNAS

Adriano Mormul
https://groups.google.com/forum/#!topic/elkarbackup-users/M2sozDgFboM

```
    1. First of all I installed elkarbackup on a server with debian linux, it served as a model for installation in jail.
    2. After I created a standard jail in FreeNAS
    3. Within this jail, I installed the ports: bash, rsync, rsnapshot, apache24, mod_php5, php5_extensions, php5_fileinfo and mysql.
    4. In the debian host , using webmin (he's very good to do it), I checked all the folders and files installed by debian elkarbackup package and copied exactly in the same locations within the jail. (This is not the correct way to install software on FreeBSD, but for now solve the problem)
    5. I created the elkarbackup user with the same user properties of debian server, but using bash as user shell ( important to run the cron job )
    6. After this I drew the elkarbackup.deb package and checked the postinst file, where are the package configuration scripts.
    7. After creating the elkarbackup database in mysql (elkarbackup database, elkarbackup user and password elkarbackup) performed this part of the scripts:

php /usr/share/elkarbackup/app/console doctrine:migrations:migrate --no-interaction
php /usr/share/elkarbackup/app/console elkarbackup:create_admin
php /usr/share/elkarbackup/app/console cache:clear
php /usr/share/elkarbackup/app/console assetic:dump
rm -rf /var/lib/elkarbackup/sessions/*

    8. In the folder /usr/local/etc/apache24/Includes, created a con elkarbackup.conf file the following content:

Alias /elkarbackup /usr/share/elkarbackup/web
<Directory "/usr/share/elkarbackup/web/">
   RewriteEngine On
   RewriteCond %{REQUEST_FILENAME} !-f
   RewriteRule ^(.*)$ /elkarbackup/app.php [QSA,L]
   AllowOverride None
   <IfVersion >= 2.3>
       Require all granted
   </IfVersion>
   <IfVersion < 2.3>
       Allow from All
   </IfVersion>
</Directory>

<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName elkarbackup
    DocumentRoot /usr/share/elkarbackup/web
    <directory /usr/share/elkarbackup/web>
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ app.php [QSA,L]
        AllowOverride None
    </directory>
    ErrorLog /var/log/elkarbackup.error.log
    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel warn
</VirtualHost>


    9. I added the following entry in the elkarbackup  user crontab:

* * * * * /usr/share/elkarbackup/app/console elkarbackup:tick

    10. When trying to run the jobs for the first time appeared several errors about not found commands, such as rsnapshot and rsync on linux they live in /usr/bin but in freebsd in /usr/local/bin.
So I just created symbolic links to solve the problem.

    11. Some problems occurred with permissions that can be easily solved with chmods and chowns.

    12. After restarting apache, elkarbackup will be available at http: //jail's ip address
using 'root' as login and password.
```

#### Notes
Details on elkarbackup in FreeNAS:

```
The rsnapshot must run as root, because there are problems with permissions using ZFS.
To do this simply clear the user's crontab elkarbackup and transfer to the root user.

other details:

On File:
/usr/share/elkarbackup/src/Binovo/ElkarBackupBundle/Controller/DefaultController.php

it was necessary to add sudo and do some syntax settings so that backups are restored.

The line that generates the command to had restored in tar was so

$ command = sprintf ('cd "% s"; /usr/local/bin/sudo tar CJF - "% s"', dirname ($ realpath), basename ($ realpath));

and to restore in zip:
  $ command = sprintf ('cd "% s"; /usr/local/bin/sudo /usr/local/bin/zip -r - "% s"', dirname ($ realpath), basename ($ realpath));

I have the Elkarbackup running on a debian box too, is perfect, simple and very easy to use.

To run it on FreeNAS there are several small adjustments need to be made, but I think I can keep up to date with the new versions.
```

### After the installation

Now you can access to Elkarbackup with: [http://ip-address/elkarbackup/app.php/login](http://ip-address/elkarbackup/app.php/login) (root/root)

**Note**: you can also use the address [http://elkarbackup](http://elkarbackup) but first you need to add your IP/name to your DNS/hosts file.

After the installation, is highly recommended:
* Change root user's password and email address (Users -> Show -> Users -> "root")
* Configure notification email server and protocol (Config -> Manage Parameters)