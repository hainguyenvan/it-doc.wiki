## Cấu hình domain với apache2 và CentOS
* Tạo một file **/etc/httpd/conf.d/app.conf**
```
<VirtualHost *:80>
    ServerName <DOMAIN-NAME>
    ProxyRequests Off
    ProxyPreserveHost On
    ProxyVia Full
    <Proxy *>
        Require all granted
    </Proxy>
    <Location />
        ProxyPass http://localhost:4200/
        ProxyPassReverse http://127.0.0.1:4200
    </Location>
</VirtualHost>
```
* Restart apache
```
apachectl restart
```
## Cấu hình ngx-admin với apache2
* Edit file package.json
```
 "start": "ng serve --host 0.0.0.0 --disableHostCheck"
```