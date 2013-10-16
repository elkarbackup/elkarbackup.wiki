### Backup job fails: "rsync: command not found"

You need to install rsync in the client ([+info](https://github.com/elkarbackup/elkarbackup/wiki/Configuration))

### Backup job fails: "permission denied (publickey,password)"

You need to copy Public Key to the client ([+info](https://github.com/elkarbackup/elkarbackup/wiki/Configuration))

### I've changed 'parameters.yml' but it doesn't work

After editing 'parameters.yml' you must clear the cache:

    /usr/share/elkarbackup/app/console cache:clear


### When I try to Restore anything I have an 'Error 404 Not Found'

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