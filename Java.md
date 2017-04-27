### 1.Hướng dẫn cài đặt java
+ Downloads java tại:
```
$ wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/7u79-b15/jdk-7u79-linux-x64.tar.gz"
```
+ Tạo một foler "jvm"
```
sudo mkdir /usr/lib/jvm/
```
+ Di chuyển vào thư mục vừa downloads và chạy câu lệnh sau:
```
tar -zxvf FILE_NAME
sudo mv jdk1.7.0_x/ /usr/lib/jvm/jdk1.7.0_x
```
+ Cài đặt java
```
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.7.0_x/jre/bin/java 0
```
+ Xét đường dẫn java 
```
sudo nano /etc/environment
JAVA_HOME="/usr/lib/jvm/jdk1.7.0_79"
```
+ Kiểm tra version java 
```
java -version
```
+ Kiểm tra đường dẫn java 
```
echo $JAVA_HOME
```
### 2.Gradle trong Java

### 3. Huong dan go bo java tren may 
+ Tham khao :https://ubuntuforums.org/showthread.php?t=2218888
+ Thuc thi cau lenh sau 
```
sudo apt-get purge openjdk*
sudo apt-get purge icedtea-* openjdk-*
```


