En otros idiomas:

<table>
    <tr>
        <td>Euskara</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Instalazioa">Instalazioa</a></td>
    </tr>
    <tr>
        <td>English</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Installation">Installation</a></td>
    </tr>
</table>

***

### Debian Wheezy (7.0)

1. Instalar algunos paquetes recomendados:

    `apt-get install debconf php5 php5-cli rsnapshot mysql-server php5-mysql acl bzip2`

    (Recordad la clave del admin de MySQL)

2. Añadir la llave del repositorio de paquetes:

    `wget -O - http://elkarbackup.org/apt/archive.gpg.key | apt-key add -`

3. Añade la siguiente línea a tu fichero _/etc/apt/sources.list_:

    `deb http://elkarbackup.org/apt/debian wheezy main`
    
    Y actualiza los índices:
    
    `apt-get update`
    
4. Instalar Elkarbackup:

    `apt-get install elkarbackup`

Ya puedes acceder a Elkarbackup a través de la dirección: [http://ip-address/elkarbackup/app.php/login](http://ip-address/elkarbackup/app.php/login) (root/root)

**Aviso**: también puedes utilizar la dirección [http://elkarbackup](http://elkarbackup) pero para ello primero necesitas configurar debidamente tu DNS o fichero hosts

Tras la instalación es altamente recomendable:
* Cambiar la clave y la dirección email de 'root' (Usuarios -> Gestionar usuarios -> "root")
* Configurar el servidor email y el protocolo (Config -> Gestionar parámetros)

[![Analytics](https://ga-beacon.appspot.com/UA-3914088-10/elkarbackup/wiki-instalacion)](https://github.com/igrigorik/ga-beacon)