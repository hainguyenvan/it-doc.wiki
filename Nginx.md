### Restart nginx
```
sudo systemctl restart nginx
```
### Config server nginx forward domain
* Path **/etc/nginx/conf.d/main.conf**
```

server {
    listen 80;

    server_name mail.landber.com;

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