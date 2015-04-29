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
 1. [Debian Jessie 8.0](https://github.com/elkarbackup/elkarbackup/wiki/Installation#debian-wheezy-80)
 2. [Debian Wheezy 7.0](https://github.com/elkarbackup/elkarbackup/wiki/Installation#debian-wheezy-70)
 3. [Ubuntu 14.04](https://github.com/elkarbackup/elkarbackup/wiki/Installation#ubuntu-1404)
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

#### 3. Add this line to your `/etc/apt/sources.list` file:

```sh
deb http://elkarbackup.org/apt/debian jessie main`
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
(changes for Ubuntu 14.04 included in the descriptions)

Execute all the commands as root:

1. Install some recommended packages:

    `apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2`
(Remember MySQL admin password!)

2. Add package repository key:

    `wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -`

3. Add this line to your _/etc/apt/sources.list_ file:
    `deb http://elkarbackup.org/apt/debian wheezy main`
    (in Ubuntu 14.04)
    `deb http://elkarbackup.org/apt/ubuntu trusty main`
    
    And update package index files:
    
    `apt-get update`
   
4. Install Elkarbackup:

    `apt-get install elkarbackup`

### Ubuntu 14.04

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
deb http://elkarbackup.org/apt/debian trusty main`
```
And update package index files:
    
```sh
apt-get update
```

#### 4. Install Elkarbackup:

```sh
apt-get install elkarbackup rsnapshot
```


### After the installation

Now you can access to Elkarbackup with: [http://ip-address/elkarbackup/app.php/login](http://ip-address/elkarbackup/app.php/login) (root/root)

**Note**: you can also use the address [http://elkarbackup](http://elkarbackup) but first you need to add your IP/name to your DNS/hosts file.

After the installation, is highly recommended:
* Change root user's password and email address (Users -> Show -> Users -> "root")
* Configure notification email server and protocol (Config -> Manage Parameters)