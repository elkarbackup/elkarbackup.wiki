Other languages:

<table>
    <tr>
        <td>Euskara</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Nola-gorde-backupak-NFS-batean">Nola gorde backupak NFS batean</a></td>
    </tr>
    <tr>
        <td>Castellano</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/C%C3%B3mo-guardar-los-backups-en-un-NFS">Cómo guardar los backups en un NFS</a></td>
    </tr>
</table>

Saving backups to NFS directory

Example NFS server:
* Host: 192.168.1.10
* Export: /mnt/vg1/elkarbackup/elkarbackup

Connect via SSH to your Elkarbackup server and:

1. Install autofs package:

    `apt-get install autofs`

2. Edit _/etc/auto.master_ file and uncomment next line:

    `/net    -host    vers=3`

    **Note**: _"vers=3"_ is needed only if you have permissions problems with NFSv4

3. Check if it's already working:

    `ls /net/192.168.1.10/mnt/vg1/elkarbackup/elkarbackup`

Your NFS resource will mount automagically. You should check if you have the [correct permissions](https://github.com/elkarbackup/elkarbackup/wiki/Troubleshooting#when-i-try-to-restore-anything-i-have-an-error-404-not-found) in this directory.

Now you can configure your new backup location from web interface: _"Config" -> "Manage backups locations"_

    Host: 192.168.1.10
    Directory: /mnt/vg1/elkarbackup/elkarbackup