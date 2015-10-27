Follow these steps:

```
cd /usr/share/elkarbackup
```

Edit app/config/parameters.yml file, change `database_driver` key and add a the new one `database_path`:

```yaml
parameters:
    database_driver: pdo_sqlite
    database_path: "/var/lib/elkarbackup/elkarbackup.sqlite"
```

Now, edit app/config.yml file and add new 'path' key:

```yaml
dbal:
    driver: %database_driver%
    host: %database_host%
    # Add new 'path' key
    path: %database_path%
    ...
```

```sh
# Install php5-sqlite
sudo apt-get install php5-sqlite

# Download an empty elkarbackup sqlite file
cd /var/lib/elkarbackup
wget https://github.com/xezpeleta/elkarbackup-sqlite/blob/master/elkarbackup.sqlite?raw=true -O elkarbackup.sqlite

# Create admin user
cd /usr/share/elkarbackup
sudo php app/console elkarbackup:create_admin
```

Now try to log in with:

```yaml
user: root
pass: root
```