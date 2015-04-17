## Prepare the development environment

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