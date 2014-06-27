### Backup job fails: "_rsync: command not found_"

You need to install rsync in the client ([+info](https://github.com/elkarbackup/elkarbackup/wiki/Configuration))

### Backup job fails: "_permission denied (publickey,password)_"

You need to copy Public Key to the client ([+info](https://github.com/elkarbackup/elkarbackup/wiki/Configuration))

### I've changed '_parameters.yml_' but it doesn't work

After editing '_parameters.yml_' you must clear the cache:

    /usr/share/elkarbackup/app/console cache:clear

### Job finished with error "File has vanished"

Probably the error is caused by a temporary file. You can exclude the directory to avoid same error.

### When I try to Restore anything I have an '_Error 404 Not Found_'

If your backup location directory is, for instance: /var/spool/elkarbackup

Check backup location directory's permissions:

    getfacl /var/spool/elkarbackup

You must have something like that:

    # file: /var/spool/elkarbackup
    # owner: elkarbackup
    # group: elkarbackup
    user::rwx
    group::r-x
    other::r-x

Else, remove all extended ACL entries:

    setfacl -bn /var/spool/elkarbackup

And restore the default permissions:

    setfacl g::r-x /var/spool/elkarbackup
    setfacl o::r-x /var/spool/elkarbackup

### Is there a way to see the generated rsnapshot configuration file?

Yes. Add "config" in your Job URL: _http://myelkarbackup/client/1/job/1/**config**_

### Can this tool make an exact copy of the permissions structure of windows?

No, Rsync (Rsnapshot) does not preserve Windows files permissions.