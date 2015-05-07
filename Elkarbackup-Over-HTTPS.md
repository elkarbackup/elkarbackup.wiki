
## Add new virtual host

We need to create a new file `/etc/apache2/sites-available/elkarbackup-ssl.conf` with the content below:

```
<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    ServerName elkarbackup
    ServerAlias elkarbackup.mydomain.com

    DocumentRoot /usr/share/elkarbackup/web

    <directory /usr/share/elkarbackup/web>
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ app.php [QSA,L]
        AllowOverride None
    </directory>

    SSLEngine on
    SSLCertificateFile      /etc/ssl/certs/ssl-cert-snakeoil.pem
    SSLCertificateKeyFile /etc/ssl/private/ssl-cert-snakeoil.key

    ErrorLog ${APACHE_LOG_DIR}/elkarbackup-ssl.error.log

    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel warn

    CustomLog ${APACHE_LOG_DIR}/elkarbackup-ssl.access.log combined
</VirtualHost>
```

## Enable the SSL module and the new vhost

In Debian **Jessie**:

```sh
sudo su
a2enmod ssl
a2ensite default-ssl
a2ensite elkarbackup-ssl
service apache2 restart
```


In Debian **Wheezy**:

```sh
sudo su
a2enmod ssl
a2ensite default-ssl.conf
a2ensite elkarbackup-ssl.conf
service apache2 restart
```

The HTTPS access should be already available!
https://ip-address/elkarbackup