# Debian Jessie and Rsnapshot issue

The Rsnapshot version available in Debian Jessie is the **1.3.1-4**. This version has an important bug [1] and **Elkarbackup won't work with it**. That's why Elkarbackup will check the installed Rsnapshot version [2]:

![Rsnapshot version warning screenshot](https://cloud.githubusercontent.com/assets/1846038/7338865/ead66282-ec59-11e4-90f1-7ff82ba84800.png)

If you want to use Elkarbackup in a Debian Jessie you have several options:

## Option 1 (recommended): Upgrade to Rsnapshot 1.3.1-6ubuntu1

This bug is fixed in Ubuntu Stable rsnapshot package, so we included it in our Elkarbackup repository (only for Jessie). Just check your **sources.list** and change all `wheezy` to `jessie`:

```sh
# Debian Jessie
deb http://cdn.debian.net/debian jessie main contrib
deb-src http://cdn.debian.net/debian jessie main contrib
deb http://security.debian.org/ jessie/updates main contrib
deb-src http://security.debian.org/ jessie/updates main contrib

# Elkarbackup repository
deb http://elkarbackup.org/apt/debian jessie main
```

All your Debian system (included the *correct* rsnapshot version) will be upgraded automatically after the following commands:

```sh
apt-get update
apt-get dist-upgrade
```

**If you don't use Elkarbackup repository** (you installed Elkarbackup downloading the deb package manually) you can upgrade Rsnapshot following these steps:

```sh
# Download deb package
wget https://launchpad.net/ubuntu/+source/rsnapshot/1.3.1-6ubuntu1/+build/6750119/+files/rsnapshot_1.3.1-6ubuntu1_all.deb
# Installation
dpkg -i rsnapshot_1.3.1-6ubuntu1_all.deb
```

## Option 2: Downgrade to Rsnapshot 1.3.1-3

```sh
# Download deb package
wget http://snapshot.debian.org/archive/debian/20110720T033111Z/pool/main/r/rsnapshot/rsnapshot_1.3.1-3_all.deb
# Installation
dpkg -i rsnapshot_1.3.1-3_all.deb
# Prevent updating
apt-mark hold rsnapshot
```

## Option 3: Patch current version

Follow these steps:
 1. Edit the file `/usr/bin/rsnapshot`
 2. Change the line 3459, removing the quotation marks

More info: https://github.com/ramLlama/rsnapshot/commit/b7886d7933bc78094847026577586a3209799ece



***

Notes:
* 1: 
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=717451
* 2: Starting from version 1.1.4

More info: https://github.com/elkarbackup/elkarbackup/issues/88