## Setup Laravel in Ubuntu 16.04
### Step 1: Install Apache2
* Run command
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
* Run command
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
* Run command
```
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```
* Check version of composer
```
composer -V
```
* Setup project example
