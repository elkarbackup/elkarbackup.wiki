1. Download latest version

    `git clone git@github.com:elkarbackup/elkarbackup.git`

    `cd elkarbackup`

2. Bootstrap the application: this will install composer and dojo

    `./bootstrap.sh`

3. Create Debian package from source

    `./makepackage.sh`


Don't forget to increment de version number [debian/DEBIAN/control](https://github.com/elkarbackup/elkarbackup/blob/master/debian/DEBIAN/control)