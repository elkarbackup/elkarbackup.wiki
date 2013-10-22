Beste hizkuntzak:

<table>
    <tr>
        <td>English</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Configuration">Configuration</a></td>
    </tr>
    <tr>
        <td>Castellano</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Configuración">Configuración</a></td>
    </tr>
</table>

***

### Linux bezeroak

```
Adibidea:
    - Bezeroaren IP helbidea: 192.168.1.12
    - Kopiatzeko direktorioa: "/var/www"
```

1. "Konfigurazioa" -> "Kudeatu Parametroak" -> "Deskargatu" Public Key

    `ssh-copy-id -i Publickey.pub root@192.168.1.12`

2. Instalatu Rsync bezeroan:

    `apt-get install rsync`

3. Sortu bezero berria (_Bezeroak -> Berria_):

    ```
    Izena: nirebezeroa
    Url: root@192.168.1.12
    Quota: -1
    Aktibo dago: BAI
    ```

4. Sortu lan berria (_Lan berria_):

    ```
    Izena: webroot
    Path: /var/www
    Aktibo dago: BAI
    Politika: Default policy
    Erabili baimen lokalak
    ```

5. Exekutatu orain!

***

### Windows bezeroak

```
Adibidea:
    - Elkarbackup IP helbidea: 192.168.1.10
    - Bezeroaren IP helbidea: 192.168.1.11
    - Kopiatu nahi dugun direktorioa: "C:\Backups"
```

Windows makinan:

1. Sortu erabiltzaile lokal berria. Adibidez, _erabiltzailea: elkarbackup | pasahitza: elkarbackup_

2. Gehitu erabiltzaile hau "Operadores de Copia" taldera

3. Deskargatu eta instalatu [cwRsyncServer](https://www.itefix.no/i2/content/cwrsync-free-edition)

    **Adi**: Instalazioan zehar 1 pausuan sortutako erabiltzaile eta pasahitza erabili

4. Aldatu rsyncd.conf fitxategia (_Inicio->Programas->cdRsyncServer->rsyncd.conf_):

    Adibidezko fitxategia:
    
    ```
    uid=0
    gid=0
    
    use chroot = false
    strict modes = false
    hosts allow = 192.168.1.10  # Elkarbackup zerbitzariaren IP helbidea. Garrantzitsua! DNS izenarekin ez dabil
    log file = rsyncd.log
    
    [myData]
    path = /cygdrive/c/Backups
    read only = true
    transfer logging = yes
    ```

5. Exekutatu "RsyncServer" zerbitzua eta konfiguratu hasieratzean bakarrik exekutatu dadin


Elkarbackup zerbitzarian:

1. Sortu bezero berria (_Bezeroak -> Berria_):
    
    ```
    Izena: mywindowsclient
    URL: 192.168.1.11:
    KUOTA: -1
    Aktibo dago: BAI
    ```

2. Sortu lan berria (_Lan berria_):
    
    ```
    Izena: BackupFiles
    Path: myData
    Aktibo dago: BAI
    Politika: Default policy
    ```

3. Exekutatu orain!