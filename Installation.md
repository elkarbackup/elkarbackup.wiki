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

### Debian Wheezy (7.0)

1. Install some recommended packages:

    `apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2`
(Remember MySQL admin password!)

2. Add package repository key:

    `wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -`

3. Add this line to your _/etc/apt/sources.list_ file:
    
    `deb http://elkarbackup.org/apt/debian wheezy main`
    
    And update package index files:
    
    `apt-get update`
 
4. Enable mod_version in Apache (and restart the server):
  
   `a2enmod version` && `service apache2 restart`
   
5. Install Elkarbackup:

    `apt-get install elkarbackup`

Now you can access to Elkarbackup with: [http://ip-address/elkarbackup/app.php/login](http://ip-address/elkarbackup/app.php/login) (root/root)

**Note**: you can also use the address [http://elkarbackup](http://elkarbackup) but first you need to add your IP/name to your DNS/hosts file.

After the installation, is highly recommended:
* Change root user's password and email address (Users -> Show -> Users -> "root")
* Configure notification email server and protocol (Config -> Manage Parameters)

[![Analytics](https://ga-beacon.appspot.com/UA-3914088-10/elkarbackup/installation)](https://github.com/igrigorik/ga-beacon)