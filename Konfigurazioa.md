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