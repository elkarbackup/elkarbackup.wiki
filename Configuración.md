Otros idiomas:

<table>
    <tr>
        <td>Euskara</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Konfigurazioa">Konfigurazioa</a></td>
    </tr>
    <tr>
        <td>English</td>
        <td><a href="https://github.com/elkarbackup/elkarbackup/wiki/Configuration">Configuration</a></td>
    </tr>
</table>

***

### Clientes Linux

```
Ejemplo:
    - Dirección IP del cliente: 192.168.1.12
    - Directorio a respaldar: "/var/www"
```

1. "Configuración" -> "Gestionar parámetros" -> "Descargar" Public Key

    `ssh-copy-id -i Publickey.pub root@192.168.1.12`

2. Instalar Rsync en el cliente:

    `apt-get install rsync`

3. Añadir nuevo cliente (_Cliente -> Nuevo_):

    ```
    Nombre: micliente
    Url: root@192.168.1.12
    Quota: -1
    Está activo: SÍ
    ```

4. Añadir nueva tarea (_Agregar tarea_):

    ```
    Nombre: webroot
    Path: /var/www
    Está activo: SÍ
    Política: Default policy
    Usar permisos locales
    ```

5. Ejecutar ahora!


***

### Clientes Windows

```
Ejemplo:
    - IP de Elkarbackup: 192.168.1.10
    - IP del cliente Windows: 192.168.1.11
    - Directorio que queremos respaldar: "C:\Backups"
```

En la máquina Windows:

1. Crear nuevo usuario local. Por ejemplo, _usuario: elkarbackup | clave: elkarbackup_

2. Añadir este usuario al grupo "Operadores de Copia"

3. Descargar e instalar [cwRsyncServer](https://www.itefix.no/i2/content/cwrsync-free-edition)

    **Atención**: Durante la instalación tendremos que utilizar el usuario/clave creado en el paso 1

4. Editar el fichero rsyncd.conf (_Inicio->Programas->cdRsyncServer->rsyncd.conf_):

    Fichero de ejemplo:
    
    ```
    uid=0
    gid=0
    
    use chroot = false
    strict modes = false
    hosts allow = 192.168.1.10  # IP del servidor Elkarbackup. Importante: no utilizar el nombre DNS
    log file = rsyncd.log
    
    [myData]
    path = /cygdrive/c/Backups
    read only = true
    transfer logging = yes
    ```

5. Ejecutar el servicio "RsyncServer" y configurarlo para que se inicie automáticamente en el arranque


En el servidor de Elkarbackup:

1. Añadir nuevo cliente (_Clientes -> Nuevo_):
    
    ```
    Nombre: mywindowsclient
    URL: 192.168.1.11:
    CUOTA: -1
    Está activo: SÍ
    ```

2. Añadir nueva tarea (_Agregar tarea_):
    
    ```
    Nombre: BackupFiles
    Path: myData
    Está activo: SÍ
    Politica: Default policy
    ```

3. Ejecutar ahora!