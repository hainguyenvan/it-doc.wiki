### 1. GlassFish
  **GlassFish** là một **WebServer** cho phép triển khai các ứng dụng web bằng java. Cũng giống như một số ứng dụng **WebServer** khác như:
+ Tomcat
+ Weblogic
+ JBoss

### 2. Cấu hình GlassFish
+ Download GlassFish
```
https://glassfish.java.net/download.html
```
+ Cấu hình GlassFish
```
CD GLASSFISH_ROOT\glassfish-4.1\glassfish4\glassfish\config
Add JAVA_HOME in file asenv.bat
set JAVA_HOME=<Java_Location>
```
+ Run GlassFish
```
CD GLASSFISH_ROOT\glassfish-4.1\glassfish4\bin
Chạy domain1 trên GlassFish Server:
asadmin start-domain domain1
Dừng domain1 trên GlassFish Server:
asadmin stop-domain domain1
```
### 3. Deploy một ứng dụng web với GlassFish
+ Download ứng dụng "Hello World"
```
https://github.com/dmatej/Glassfish/blob/master/v2/www/ja/downloads/quickstart/hello.war
```

### 4. Tham khảo
+ http://o7planning.org/vi/10223/huong-dan-cai-dat-va-cau-hinh-glassfish-web-server
+ http://o7planning.org/en/10223/installing-and-configuring-glassfish-web-server
