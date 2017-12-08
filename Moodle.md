# Ubuntu 16.04
### 1. Open up Terminal and install the following
```
$ sudo apt-get update
$ sudo apt-get install apache2 mysql-client mysql-server php7.0 libapache2-mod-php7.0
```

## 2. Install additinal software
```
$ sudo apt-get install graphviz aspell php7.0-pspell php7.0-curl php7.0-gd php7.0-intl php7.0-mysql php7.0-xml php7.0-xmlrpc php7.0-ldap php7.0-zip
```

+ **Restart Apache so that the modules are loaded correctly**
```
$ sudo service apache2 restart
```

+ **We will be using Git install/update**
```
$ sudo apt-get install git
```

## 3. Download Moodle
+ Install the following
```
$ cd /opt
$ sudo git clone git://git.moodle.org/moodle.git
$ cd moodle
```
+ Retrieve a list of each branch available
```
$ sudo git branch -a
```
+ Tell git which branch to track or use
```
$ sudo git branch --track MOODLE_31_STABLE origin/MOODLE_31_STABLE
```
+ Finally, Check out the Moodle version specified
```
$ sudo git checkout MOODLE_31_STABLE
```
## 4, Copy local repository to /var/www/html/
+ Install the following
```
$ sudo cp -R /opt/moodle /var/www/html/
$ sudo mkdir /var/moodledata
$ sudo chown -R www-data /var/moodledata
$ sudo chmod -R 777 /var/moodledata
$ sudo chmod -R 0755 /var/www/html/moodle
$ sudo chmod -R 777 /var/www/html/moodle
```
+ After you have ran the installer and you have moodle setup, you NEED to revert permissions so that it is no longer writable using the below command.
```
$ sudo chmod -R 0755 /var/www/html/moodle
```

## 5. Setup MySQL Server
```
$ sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```
+ Scroll down to the [mysqld] section and under Basic Settings add the following line under the last statement. if you want to add you have to press the "insert" button on your keyboard. this is usually above the "delete" button. this allows you to add some text.
```
default_storage_engine = innodb
innodb_file_per_table = 1
innodb_file_format = Barracuda
```
+ Restart MySQL Server for changes to take affect
```
sudo service mysql restart
```
+ Use the password you created in step 1
```
mysql -u root -p
```
```
mysql>CREATE DATABASE moodle DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
```

+ Where it says "moodledude" and "passwordformoodledude" you should change to the username and password of your choosing.
```
mysql>create user 'moodleadmin'@'localhost' IDENTIFIED BY 'moodleadmin';
mysql>GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,CREATE TEMPORARY TABLES,DROP,INDEX,ALTER ON moodle.* TO moodleadmin@localhost IDENTIFIED BY 'moodleadmin';
mysql>quit;
```

## 6. References
+ https://docs.moodle.org/31/en/Step-by-step_Installation_Guide_for_Ubuntu

## Note
+ Change Your localhost Moodle Admin Password
```
cd moodleroot // cd to wherever your install is at :)
php admin/cli/reset_password.php // Run change pw script with PHP
== Password reset == 
enter username (manual authentication only)
: admin
Enter new password
: **********
Password changed
```

## 7. Error
+ Installing the optional MBSTRING library is highly recommended in order to improve site performance, particularly if your site is supporting non-Latin languages.
```
$ sudo apt-get install php-mbstring
$ sudo service apache2 restart
```
+ Installing the optional SOAP extension is useful for web services and some plugins.
```
$ sudo apt-get install php-soap
$ sudo service apache2 restart
```

# 14.04
## Install Apache/MySQL/PHP
```
$ sudo apt-get install vim
$ sudo apt-get update
$ sudo apt-get install apache2 mysql-client mysql-server php5
$ sudo apt-get install graphviz aspell php5-pspell php5-curl php5-gd php5-intl php5-mysql php5-xmlrpc php5-ldap clamav
$ sudo service apache2 restart
$ sudo apt-get install git-core
```
## Download Moodle
```
$ cd /opt
$ sudo git clone git://git.moodle.org/moodle.git
$ cd moodle
$ sudo git branch -a
$ sudo git branch --track MOODLE_31_STABLE origin/MOODLE_31_STABLE
$ sudo git checkout MOODLE_31_STABLE
```
## Copy local repository to /var/www/html/
```
$ sudo cp -R /opt/moodle /var/www/html/
$ sudo mkdir /var/moodledata
$ sudo chown -R www-data /var/moodledata
$ sudo chmod -R 777 /var/moodledata
$ sudo chmod -R 0755 /var/www/html/moodle
$ sudo chmod -R 777 /var/www/html/moodle
```
## Setup MySQL Server
```
$ sudo vi /etc/mysql/my.cnf
default_storage_engine = innodb
innodb_file_per_table = 1
innodb_file_format = Barracuda
$ sudo service mysql restart
```
## Setup Data Base

## Ref
+ https://docs.moodle.org/29/en/Step-by-step_Installation_Guide_for_Ubuntu

