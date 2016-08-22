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

#### 3. Hướng dẫn tạo một project bằng maven 
+ Tạo một project với maven
+ Tạo một file App.java có nội dung sau 
```
package app;

/**
 * Created by rombk on 23/08/2016.
 */
public class App {

  public static void main(String[] args) {
    System.out.println("Maven demo");
  }
}
```
+ Biuld project
```
mvn package
```
+ Chạy file java 
```
$ cd ../target
$ java -cp maventest-1.0-SNAPSHOT.jar app.App
```




