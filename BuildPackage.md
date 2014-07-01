Requirements:
```
git php5-cli curl acl lintian
```

1. Download latest version

    `git clone https://github.com/elkarbackup/elkarbackup.git`

    `cd elkarbackup`

2. Bootstrap the application: this will install composer and dojo

    `./bootstrap.sh`

3. Create Debian package from source

    `./makepackage.sh`

**Warning**
If you have an error related with preg_replace(), you need to change file RegisterKernelListenersPass.php. [More info](https://github.com/symfony/symfony/commit/b22d2ff925d25274b7c35a3a5678e1fcb696609b)