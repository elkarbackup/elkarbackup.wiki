Follow these steps:

Edit app/config/parameters.yml file, change `database_driver` key and add a the new one `database_path`:

```yaml
parameters:
    database_driver: pdo_sqlite
    database_path: "/var/lib/sqlite/elkarbackup.sqlite"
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

# That would be the good way, but it doesn't work
#php app/console doctrine:schema:update --force
#php app/console doctrine:migrations:migrate

# So download a ready-to-work elkarbackup.sqlite file
# TODO
```