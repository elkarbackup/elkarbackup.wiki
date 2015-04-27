# Debian Jessie and Rsnapshot issue

In Debian Jessie the Rsnapshot version we have in the repository is 1.3.1-4. This version has an important bug [1] and **Elkarbackup won't work with it**.

If you want to use Debian Jessie you have several options:

## Option 1: Downgrade to Rsnapshot 1.3.1-3

```sh
# Download deb package
wget http://snapshot.debian.org/archive/debian/20110720T033111Z/pool/main/r/rsnapshot/rsnapshot_1.3.1-3_all.deb
# Installation
dpkg -i rsnapshot_1.3.1-3_all.deb
# Prevent updating
apt-mark hold rsnapshot
```

## Option 2: Patch current version

Follow these steps:
 1. Edit the file `/usr/bin/rsnapshot`
 2. Change the line 3459, removing the quotation marks

More info: https://github.com/ramLlama/rsnapshot/commit/b7886d7933bc78094847026577586a3209799ece

## Option 3: Update to a newer version

```sh
# Download deb package
wget https://launchpad.net/ubuntu/+source/rsnapshot/1.3.1-6ubuntu1/+build/6750119/+files/rsnapshot_1.3.1-6ubuntu1_all.deb
# Installation
dpkg -i rsnapshot_1.3.1-6ubuntu1_all.deb
```

1: 
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=717451