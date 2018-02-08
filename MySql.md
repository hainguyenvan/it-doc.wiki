## 1. Install Mysql-Workbench
+ Run commands 
```
$ sudo apt-get install mysql-workbench
```
## 2. Change pass root in MySql
+ Run command
```
$ sudo /etc/init.d/mysql stop
$ sudo mkdir /var/run/mysqld/
$ sudo chown mysql /var/run/mysqld/
$ sudo mysqld_safe --skip-grant-tables &
mysql -uroot
use mysql;
update user set authentication_string=PASSWORD("NEW_PASSWORD_GOES_HERE") where User='root';
flush privileges;
quit;
$ sudo /etc/init.d/mysql stop
$ sudo /etc/init.d/mysql start
```
+ Ref
http://rricketts.com/reset-root-password-mysql-5-7-ubuntu-16-04-lts/