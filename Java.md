### 1.Hướng dẫn cài đặt java
+ Downloads java tại:
```
http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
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


