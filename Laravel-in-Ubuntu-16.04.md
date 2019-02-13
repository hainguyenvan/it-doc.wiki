## Setup Laravel in Ubuntu 16.04
### Step 1: Install Apache2
* Run the commands
```
sudo apt update
sudo apt install apache2
```
* After installing, the commands bellow can be used to stop, start an enable Apache2 service
```
sudo systemctl stop apache2.service
sudo systemctl start apache2.service
sudo systemctl enable apache2.service
```

### Step 2: Install PHP 7.2 and Related Modules
* Run the commands
```
sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql
```
* After install PHP, run the commands below to open PHP-FPM default file.
```
sudo nano /etc/php/7.2/apache2/php.ini
```
* Then make the change the following lines below in the file and save.
```
memory_limit = 256M
upload_max_filesize = 64M
cgi.fix_pathinfo=0
```

### Step 3: Install Composer to Download Laravel
* Run the commands
```
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```
* Check version of composer
```
composer -V
```
* Setup project example
```
cd /var/www/html
sudo composer create-project laravel/laravel MyProject --prefer-dist
```
* Set permissions of that directory
```
sudo chown -R www-data:www-data /var/www/html/MyProject/
sudo chmod -R 755 /var/www/html/MyProject/
```

### Step 4: Configure Apache2
* Run the commands below to create a new configuration file called laravel.conf
```
sudo nano /etc/apache2/sites-available/laravel.conf
```
* Then copy and paste the content below into file and save it
```
<VirtualHost *:80>   
  ServerAdmin admin@example.com
     DocumentRoot /var/www/html/MyProject/public
     ServerName example.com

     <Directory /var/www/html/MyProject/public>
        Options +FollowSymlinks
        AllowOverride All
        Require all granted
     </Directory>

     ErrorLog ${APACHE_LOG_DIR}/error.log
     CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

### Step 5: Enable the Laravel and Rewrite Module
* After configuring the VitualHost above, enable it by running the commands below
```
sudo a2ensite laravel.conf
sudo a2enmod rewrite
```

### Step 6: Restart Apache2
* Run the commands
```
sudo systemctl restart apache2.service
```