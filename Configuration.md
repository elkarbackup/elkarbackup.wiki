In other languages:

<table>
    <tr>
        <td>Euskara</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Konfigurazioa">Konfigurazioa</a></td>
    </tr>
    <tr>
        <td>Castellano</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Configuración">Configuración</a></td>
    </tr>
</table>

***

### Linux clients

Client IP address: 192.168.1.12

1. "Config" -> "Manage Parameters" -> "Download" Public Key

    `ssh-copy-id -i Publickey.pub root@192.168.1.12`

2. Install Rsync in the client:

    `apt-get install rsync`

3. "Clients" -> "New"

    > Name: myclient

    > Url: root@192.168.1.12

    > Quota: -1

    > Is active: YES

4. "Add job"

    > Name: webroot

    > Path: /var/www

    > Is active: YES

    > Policy: Default policy

    > Use local permissions
    