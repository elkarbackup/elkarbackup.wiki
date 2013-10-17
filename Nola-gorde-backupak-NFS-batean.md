Beste hizkuntzak:

<table>
    <tr>
        <td>English</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Saving-backups-to-NFS-directory">Saving backups to NFS directory</a></td>
    </tr>
    <tr>
        <td>Castellano</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/C%C3%B3mo-guardar-los-backups-en-un-NFS">Cómo guardar los backups en un NFS</a></td>
    </tr>
</table>

Adibidez, NFS zerbitzari hau izanik:
* Host: 192.168.1.10
* Export: /mnt/vg1/elkarbackup/elkarbackup

Lehenik eta behin SSH bidez Elkarbackup zerbitzarira konektatu eta:

1. Instalatu autofs paketea:

    `apt-get install autofs`

2. Aldatu _/etc/auto.master_ fitxategia eta deskomentatu honako lerro hau:

    `/net    -host    vers=3`

    **Note**: _"vers=3"_ is needed only if you have permissions problems with NFSv4

3. Begiratu eta jadanik badabilen:

    `ls /net/192.168.1.10/mnt/vg1/elkarbackup/elkarbackup`

Gure NFS direktorioa automagikoki montatu beharko litzateke. Direktorio honetan [beharrezko baimenak](https://github.com/elkarbackup/elkarbackup/wiki/Troubleshooting#when-i-try-to-restore-anything-i-have-an-error-404-not-found) ditugun konprobatzea gomendatzen da.

Orain bai, zure backu kokapen berria konfiguratu dezakezu web interfazetik: _"Konfigurazioa" -> "Backup kokapena kudeatu"_

    Host: 192.168.1.10
    Karpeta: /mnt/vg1/elkarbackup/elkarbackup