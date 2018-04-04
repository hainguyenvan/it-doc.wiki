### Install wordpress
+ Install Apache2
+ Install PHP
+ Install Mysql

### Fix error Wordpress did infinite 301 redirect loop
+ http://www.violato.net/blog/php/88-wordpress-did-infinite-301-redirect-loop

### Ref
https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lamp-on-ubuntu-16-04

### Deploy wordpress to server
+ Run mysql
```
SET SQL_SAFE_UPDATES=0;
UPDATE tn_options SET option_value = replace(option_value, 'http://thongnhat.io', 'http://192.168.1.14') WHERE option_name = 'home' OR option_name = 'siteurl';
UPDATE tn_posts SET guid = replace(guid, 'http://thongnhat.io', 'http://192.168.1.14');
UPDATE tn_posts SET post_content = replace(post_content, 'http://thongnhat.io', 'http://192.168.1.14');
```
+ Config Apache allow access category
```
I changed the file /etc/httpd/conf/httpd.conf in section:
<Directory "/var/www/html">
	Line changed is:
	AllowOverride None
	to
	AllowOverride All
```
### Ref
https://docs.google.com/document/d/1GpigVJnMTcDAgMRozpt38MYeXshdzqx7c_u4rUaLrM8/edit
http://www.wpbeginner.com/beginners-guide/how-to-add-keywords-and-meta-descriptions-in-wordpress/
	