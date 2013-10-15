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