## Testing

In Debian Jessie:

```sh
sudo su
a2ensite default-ssl
a2enmod ssl
service apache2 restart
```

https://ip-address/elkarbackup

## Add new vhost elkarbackup-ssl

/etc/apache2/sites-available/elkarbackup-ssl.conf

```
<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    ServerName elkarbackup
    ServerAlias elkarbackup.tknika.net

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

a2enmod ssl
a2ensite elkarbackup-ssl.conf (in Wheezy)
a2ensite elkarbackup-ssl (in Jessie)