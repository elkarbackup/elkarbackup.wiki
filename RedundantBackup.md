After you’ve got Elkarbackup server configured making backups of your files, **you should consider backing up your backups in other location**.

Elkarbackup includes a script that allows you backing up your backups:
* It will synchronize all backups from Elkarbackup to your Secondary Backup (SB)
* It will dump Elkarbackup's MySQL data to elkarbackup.sql file
* It will copy pre-scripts and post-scripts uploaded to "/var/spool/elkarbackup/uploads"

## Configuring the Redundant Backup

```
Example:
    - Elkarbackup IP address: 192.168.1.10
    - Secondary Backup (SB): 192.168.1.20
```

1. Install rsync client in the SB host:

    `apt-get install rsync`

2. Create user 'elkarbackup' in the SB host:

    `adduser elkarbackup`

3. Generate RSA key:

    ```
    su - elkarbackup
    ssh-keygen -t rsa
    ```

4. Show and copy the generated public key:

    `cat /home/elkarbackup/.ssh/id_rsa.pub`

    Copy the public key, for instance:
    
    ```
    ssh-rsa
    AAAAB3NzaC1yc2EAAAADAQABAAABAQCuklE6TI16fU5pmTeU4APrSgG24eblwQdnHNtntUIIRSyAkAe
    mPil2GDpufXgPKqT+FQV02z4JiaoTMMhQpsGqS/Shz/KE/MA7pm8k9v6qnFKVpY6HXZZyvgYhH+Yy6F
    xxDk+QGQqQMnabzmanyxcBBdQ3ZdluYbwT5kdlgAJR8eTlN/M08hrKKeQGbEVXP3GCPWYsiDV2p6VgR
    gkPzCSWUgMP63668ZAoNq8mlhW8RF+BEYDF9TPh7PJaEhc+Ea5LiiggD/E2lqQmFGYTqbjELKT4b97y
    6nDj+2UIG0pvqZ/dN0ZMdsCMX577e8ppkafMqgwGT3D7Af4gD9KninL3 ElkarBackup@Secundario
    ```
    
5. Add new authorized key in Elkarbackup (_Config -> Repository backup script -> Add key_)

    Paste here the key copied in the step before.

6. From the same place, download "Backup script". You can leave it in a new directory in your SB host and execute it:

    ```
    cd /home/elkarnet/secondarybackup/
    chmod 755 copyrepository.sh
    ./copyrepository.sh
    ```
   The script will import all data from Elkarbackup!

### Automating redundant copy task

1. If you want you can configure a Cron task for executing this script every day/week:

    `crontab -e -u elkarbackup`

    For instance, I want to copy the repository every sunday at 10.00am, so I've let my cron like this:
    
    ```
    MAILTO=myusername@mydomain.com
    00 10 * * 0 cd /home/elkarbackup/secondarybackup && ./copyrepository.sh
    ```

    *Note*: If you're not able to send emails from your server, you can use other SMTP server as smarthost:
    
    `dpkg-reconfigure exim4-config`

    (Select, for instance, "smarthost, without local mail" option)

2. If you want, you can keep your SB computer powered off and switch it on only before execute the script using WoL protocol:
    
    Log in to your Elkarbackup main server and install wakeonlan:
    
    `apt-get install wakeonlan`
    
    Test if it works:
    
    `wakeonlan -i 192.168.1.255 <MAC address>`
    
    Add a job for switching your SB computer on:
    
    ```
    crontab -e
    ### Add this line
    50 9 * * 0 wakeonlan -i 192.168.1.255 00:0f:43:3a:22
    ###
    ```
    
    It will wake up your SB computer 10 minutes before script execution

3. Finally, if we want to power off the computer after the copy:
    
    `echo "shutdown" >> /home/elkarbackup/secondarybackup/copyrepository.sh`