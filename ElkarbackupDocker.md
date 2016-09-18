# Elkarbackup Docker container

## First attempt, what we need

1. Create an empty container
2. Download the latest Elkarbackup release and extract it

```sh
wget -O latest.tar.gz $(curl -s https://api.github.com/repos/elkarbackup/elkarbackup/releases/latest|grep "tarball_url"|cut -d '"' -f 4)
tar xzvf latest.tar.gz && rm latest.tar.gz
```

3. Move it to the installation directory

```sh
mv elkarbackup-elkarbackup-* /opt/elkarbackup
```