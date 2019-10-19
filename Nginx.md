### Restart nginx
```
sudo systemctl restart nginx
```
### Config server nginx forward domain
* Path **/etc/nginx/conf.d/main.conf**
```

server {
    listen 80;

    server_name domain.com;

    location / {
        proxy_pass http://localhost:8001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

```
### HTTPS
```
server {
    listen    80;
    server_name  authservice.admin.bot24h.vn;
    return    301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    ssl on;
    ssl_certificate /home/dev/chatbot-ssl/bot24h.vn/278715478.crt;
    ssl_certificate_key /home/dev/chatbot-ssl/bot24h.vn/bot24h_privatekey.key;
    server_name authservice.admin.bot24h.vn;
    server_tokens off;

    proxy_set_header X-Forwarded-Scheme $scheme;

    #location / {
    #    root   /var/www/html;
    #    index  index.html index.htm index.php;
    #}

    location / {
        proxy_pass http://localhost:8000/admin;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /var/www/html;
    }
}
```

### Fix bug error SELinux is preventing the connection as there is no policy allowing the connection.
```
# setsebool -P httpd_can_network_connect true
# systemctl restart nginx
```
* https://unix.stackexchange.com/questions/196907/proxy-nginx-shows-a-bad-gateway-error