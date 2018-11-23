## Add confix https of docker nginx
```
server {
    listen 443;
    ssl on;
    ssl_certificate /etc/ssl/iris_ssl.crt;
    ssl_certificate_key /etc/ssl/iris_ssl.key;
    server_name localhost;
    server_tokens off;

    proxy_set_header X-Forwarded-Scheme $scheme;
 
    location / {
        root   /var/www/html;
        index  index.html index.htm index.php;
    }
    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /var/www/html;
    }

    # PHP: php7-fpm
    location ~ \.php$ {
      try_files $uri =404;
      fastcgi_split_path_info ^(.+\.php)(/.+)$;
      fastcgi_pass php:9000;
      fastcgi_index index.php;
      include fastcgi_params;
      fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
      fastcgi_param PATH_INFO $fastcgi_path_info;
    }
}
```
##  Config file .hataccsess
```
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /bds-du-an-iris/wordpress/
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /bds-du-an-iris/wordpress/index.php [L]
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</IfModule>
# END WordPress
```
##  Config wordpress/wp-config.php after line  define('WP_DEBUG', false)
```
// Config SSL
define( 'FORCE_SSL_ADMIN', true );
if (strpos($_SERVER['HTTP_X_FORWARDED_PROTO'], 'https') !== false)  
    $_SERVER['HTTPS']='on';
```
## Intsall plugin SSL Insecure Content Fixer
* https://wordpress.org/plugins/ssl-insecure-content-fixer/

## Install plugin WordPress HTTPS (SSL)
* https://wordpress.org/plugins/wordpress-https/

## Edit URL in tables wp_options
* Changes **http to https**