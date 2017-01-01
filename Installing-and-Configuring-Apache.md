## Installing Apache
Open a terminal on your server and, with root privileges, type: `apt-get install apache2` - follow the prompts to install Apache on your system. Once the installation is complete, move on to the next steps.

## Configuring a Basic Proxy-Pass within Apache
A proxy-pass allows you to present content from a different locally running web-server through Apache, whilst allowing you to hide the original web server and use any arbitrary sub-domain you like. Configuring a proxy-pass is essential for using SSL encryption with Tktr, as Apache provides the SSL encryption and decryption mechanics and passes only the decrypted data through to the local Tktr instance - meaning that Tktr does not need to implement an SSL encryption system.

To proceed first execute the following commands with root privileges, these commands will enable the Apache extension modules for performing a HTTP proxy-pass:

```bash
$> a2enmod proxy proxy_http
Enabling module proxy.
Enabling module proxy_http.
To activate the new configuration, you need to run:
  service apache2 restart
$> service apache2 restart
```

With modproxy enabled, its time to create a new site configuration for Tktr. With your favourite command line text editor, create or open the file `/etc/apache2/sites-available/tktr.conf`. Add the following lines to the file:

```
<VirtualHost tickets.mydomain.com:80>
    # Setup to use your subdomain of choice
    ServerName tickets.mydomain.com
    ServerAdmin myadmin@mydomain.com

    # Configure the proxy-pass of the root of the subdomain
    ProxyRequests On
    ProxyVia On
    ProxyPass "/" "http://127.0.0.1:6543/"
    ProxyPassReverse "/" "http://127.0.0.1:6543/"

    # Configure error logs
    ErrorLog ${APACHE_LOG_DIR}/tktr.error.log
    CustomLog ${APACHE_LOG_DIR}/tktr.custom.log combined
</VirtualHost>
```