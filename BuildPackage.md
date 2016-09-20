# Building Debian package

## Attention! Ubuntu 16.04 package
Provisionally we have to modify `debian/DEBIAN/control` file to generate an alternative Ubuntu 16.04 package:

```
Version: XXX-xenial
Depends: acl, debconf, php, php-cli, rsnapshot, mysql-client, php-mysql, sudo, apache2, libapache2-mod-php, php-ssh2
```

## Requirements
First of all, you need to have these packages installed:
```bash
# Debian Jessie and Ubuntu 14.04
apt-get install git php5-cli curl acl lintian fakeroot zip unzip

# Ubuntu 16.04
sudo apt-get install git curl acl lintian fakeroot zip unzip php-cli php-xml php-ssh2
```

## Package version
Don't forget to increment package version number on the file `debian/DEBIAN/control`

You also should change login page version number: `src/Binovo/ElkarBackupBundle/Resources/views/Default/login.html.twig`

## Changelog

We need to generate a valid changelog for Debian:

```sh
# if dhc is not installed: apt-get install devscripts
dch -v 1.2.0 -m
```

It will generate a changelog file under DEBIAN directory.

## Package generation
 - Download latest version
```bash
git clone https://github.com/elkarbackup/elkarbackup.git
cd elkarbackup
```
 - Bootstrap the application: this will install composer and dojo

```bash
./bootstrap.sh
```

 - Create Debian package from source

```bash
./makepackage.sh
```

**Warning**
If you have an error related with preg_replace(), you need to change file `elkarbackup/vendor/symfony/symfony/src/Symfony/Bundle/FrameworkBundle/DependencyInjection/Compiler/RegisterKernelListenersPass.php`. [More info](https://github.com/symfony/symfony/commit/b22d2ff925d25274b7c35a3a5678e1fcb696609b)