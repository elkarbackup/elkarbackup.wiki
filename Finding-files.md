# Finding files to restore

If you are looking for some file in a backup directory and you don't remember where is it or what version to choose, there is a way to do it by its name. **This script will only show you all the different versions**:

```bash
#! /bin/bash


if [ $# -ne 2 ];
then
    echo "USAGE: $0 <directory> <string>"
    exit 1
else
    DIR=$1
    STR=$2
fi

find "$DIR" -name "$STR" -exec ls -i {} \; | sort -s -n -k 1,1| awk ' { t = $1; $1 = $2; $2 = t; print; } '| uniq -f 1 | awk '{ print $1 }'

```

For example, if you are looking for any file named "config.php":

```
./find-one-inode.sh /var/spool/elkarbackup/backups/0001/0001/ config.php
```