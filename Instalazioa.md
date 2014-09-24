Beste hizkuntzetan:

<table>
    <tr>
        <td>English</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Installation">Installation</a></td>
    </tr>
    <tr>
        <td>Castellano</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Instalación">Instalación</a></td>
    </tr>
</table>

***

### Debian Wheezy (7.0)

1. Gomendatutako hainbat pakete instalatu:

    `apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2`

    (Gogoratu MySQL admin erabiltzailearen pasahitza!)

2. Gehitu errepositorioaren giltza:

    `wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -`

3. Gehitu honako lerro hau zure _/etc/apt/sources.list_ fitxategian:

    `deb http://elkarbackup.org/apt/debian wheezy main`

   Ubuntu 14.04-n:
   `deb http://elkarbackup.org/apt/ubuntu trusty main`
    
    Eta eguneratu indizeak:
    
    `apt-get update`
    
4. Instalatu Elkarbackup:

    `apt-get install elkarbackup`

Elkarbackup-era sartu zaitezke honako helbide honen bitartez: [http://ip-address/elkarbackup/app.php/login](http://ip-address/elkarbackup/app.php/login) (root/root)

**Oharra**: nahi izanez gero [http://elkarbackup](http://elkarbackup) helbidea ere erabili dezakezu, baina aurretik zure IP/izena DNS edo hosts fitxategian behar bezala konfiguratu beharko duzu

Behin instalazioa bukatuta, oso gomendagarria da honako hauek egitea:
* Aldatu 'root' erabiltzailearen pasahitza eta email helbidea (Erabiltzaileak -> Kudeatu erabiltzaileak -> "root")
* Konfiguratu email zerbitzaria eta protokoloa (Konfigurazioa -> Kudeatu Parametroak)


[![Analytics](https://ga-beacon.appspot.com/UA-3914088-10/elkarbackup/instalazioa)](https://github.com/igrigorik/ga-beacon)