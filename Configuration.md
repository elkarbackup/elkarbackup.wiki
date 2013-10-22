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
    

### Windows client

```
    Client IP address: 192.168.1.11
    Elkarbackup IP address: 192.168.1.10
```

In the Windows machine:

1. Create new local user. For instance, _user: elkarbackup | pass: elkarbackup_

2. Add this user to the Backup Operators group

3. Download and install [cwRsyncServer](https://www.itefix.no/i2/content/cwrsync-free-edition)

    **Note**: During the installation process use the user/password created in step 1

4. Edit rsyncd.conf (_Start->Programs->cdRsyncServer->rsyncd.conf_):

    Example file:
    
    ```
    uid=0
    gid=0
    
    use chroot = false
    strict modes = false
    hosts allow = 192.168.1.10  # Elkarbackup server IP address. Important: DNS name will not work!
    log file = rsyncd.log
    
    [myData]
    path = /cygdrive/c/Backups
    read only = true
    transfer logging = yes
    ```

5. Run service "RsyncServer" and configure if for auto-start

In Elkarbackup:

1. Create new client (_Clients -> New_):
    
    ```
    Name: mywindowsclient
    URL: 192.168.1.11:
    CUOTA: -1
    ```

2. Create new job (_Add Job_):
    
    ```
    Name: BackupFiles
    Path: myData
    ```

3. Execute the job!