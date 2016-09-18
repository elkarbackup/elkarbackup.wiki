# Elkarbackup Docker container

## First attempt, what we need

- Create an empty container and install the required dependencies

```sh
apt-get update && apt-get install curl tar
```

- Download the latest Elkarbackup release and extract it

```sh
curl -o latest.tar.gz $(curl -s https://api.github.com/repos/elkarbackup/elkarbackup/releases/latest|grep "tarball_url"|cut -d '"' -f 4)
tar xzvf latest.tar.gz && rm latest.tar.gz
```

- Move it to the installation directory

```sh
mv elkarbackup-elkarbackup-* /opt/elkarbackup
```