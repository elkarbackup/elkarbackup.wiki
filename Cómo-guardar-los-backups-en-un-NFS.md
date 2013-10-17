Other languages:

<table>
    <tr>
        <td>Euskara</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Nola-gorde-backupak-NFS-batean">Nola gorde backupak NFS batean</a></td>
    </tr>
    <tr>
        <td>English</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Saving-backups-to-NFS-directory">Saving backups to NFS directory</a></td>
    </tr>
</table>

Pongamos, por ejemplo, que tenemos el siguiente servidor NFS:
* Host: 192.168.1.10
* Export: /mnt/vg1/elkarbackup/elkarbackup

Primero necesitamos conectarnos por SSH a nuestro servidor Elkarbackup:

1. Instala el paquete autofs:

    `apt-get install autofs`

2. Edita el fichero _/etc/auto.master_ y descomenta la siguiente línea:

    `/net    -host    vers=3`

    **Aviso**: _"vers=3"_ solo es necesario si tenemos problemas de permisos al montar NFSv4

3. Comprueba que funciona:

    `ls /net/192.168.1.10/mnt/vg1/elkarbackup/elkarbackup`

Al hacer un simple 'ls', tu recurso NFS se montará automágicamente. Deberías comprobar si tienes [permisos adecuados](https://github.com/elkarbackup/elkarbackup/wiki/Troubleshooting#when-i-try-to-restore-anything-i-have-an-error-404-not-found) en este directorio.

Ahora sí, ya puedes cambiar la ubicación de los backups desde la interfaz web: _"Config" -> "Ubicación de backups"_

    Host: 192.168.1.10
    Directorio: /mnt/vg1/elkarbackup/elkarbackup