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