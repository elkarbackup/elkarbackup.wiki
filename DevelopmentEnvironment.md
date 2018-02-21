# Prepare the development environment

## Method 1: using Docker
### Requirements
- docker-ce (17.12.0) downloaded from [Docker repositories](https://docs.docker.com/install/)
- docker-compose installed from [docker-compose](https://docs.docker.com/compose/)
- acl

### Docker-compose
In your elkarbackup development directory (empty by the moment), create the file `docker-compose.yml` with the following content:

```yaml
version: '2'

services:

  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: changeme

  elkarbackup:
    image: elkarbackup/elkarbackup:dev
    ports:
      - 80:80
      - 443:443
    links:
      - db
    depends_on:
      - db
    environment:
      EB_DB_PASSWORD: changeme
      EB_PATH: /usr/local/elkarbackup
      EB_VERSION: https://github.com/elkarbackup/elkarbackup.git
    volumes:
      - ./elkarbackup-source:/usr/local/elkarbackup
```

By default it will pull the latest development version from our GitHub. If you already forked the elkarbackup repository, you can change the EB_VERSION envar using your own fork git-URL.

Now, run the following command:

```
$ docker-compose up
```

It will start the ElkarBackup installation inside the container. Once the installation is finished, you can access to the web UI using the address: http://localhost/elkarbackup/

- You will find the source in `./elkarbackup-source` directory (outside the container, in your current directory) and `/usr/local/elkarbackup` (inside the container)
- By default this directory will be owned by `root`, so if you want to use your text editor with your user, you must change the permissions to the : `sudo setfacl -R -m u:$(id -un):rwx elkarbackup-source/src/`
- Do you want to run symfony commands? Try this: `docker-compose exec elkarbackup /usr/local/elkarbackup/app/console/ cache:clear`

Finally:
```sh
# Stop the containers
docker-compose stop

# Start the containers
docker-compose start

# Delete the containers
docker-compose down

# Recreate the containers
docker-compose up
```

## Method 2: using Vagrant and ansible (deprecated)
### Requirements
We need the following tools installed to prepare our development environment in a VM
* VirtualBox 4.1 or higher
* Vagrant 1.4 or higher
* Ansible 1.6 or higher
* Optional: Git

### Instructions
Using an empty Debian Wheezy Vagrant box and some Ansible roles, we will generate our development VM:

```sh
# Clone elkarbackup-vm (if you prefer, you can download the zip file)
$ git clone https://github.com/elkarbackup/elkarbackup-vm.git
# Vagrant up!
$ cd dev
$ vagrant up
$ vagrant ssh
```

It will last +10 min. After connecting (`vagrant ssh`), you can modify ElkarBackup source on `/vagrant/elkarbackup` and you will see your changes immediatelly in your browser at http://192.168.33.10/elkarbackup .

Why `/vagrant/elkarbackup`? Just because VirtualBox will share it with your local computer (under `elkarbackup-vm/dev/elkarbackup`)! So still better: you can use your favorite editor in your desktop environment. Example:

```sh
cd elkarbackup-vm/dev/elkarbackup
atom
```

More info at: https://github.com/elkarbackup/elkarbackup-vm

### Useful commands

Useful Vagrant commands (in local):
```sh
#Connecting to the VM
vagrant ssh
#Shutdown VM
vagrant shutdown
#Just start a VM
vagrant reload
#Delete a VM
vagrant destroy
```

Useful ElkarBackup commands (in the VM):
```sh
# If you change a twig file
sudo /usr/share/elkarbackup/app/console cache:clear
# If you change a js file
sudo /usr/share/elkarbackup/app/console assetic:dump
```
```