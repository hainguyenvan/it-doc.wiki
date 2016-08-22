#### 1. Tham khao 
+ https://maven.apache.org/install.html
+ http://www.mkyong.com/maven/how-to-install-maven-in-ubuntu/

#### 2. Huong dan cai dat maven 
+ Dowloads maven về máy 
http://maven.apache.org/download.cgi
+ Thực  thi câu lệnh sau 
```
unzip apache-maven-3.3.9-bin.zip
or
tar xzvf apache-maven-3.3.9-bin.tar.gz
```
+ Thêm đường dẫn vào file **/etc/environment**
```
# sudo nano /etc/environment
Add ROOT_MAVEN/bin
$ source /etc/environment
```
+ Kiểm tra version maven
```
mvn -v
```



