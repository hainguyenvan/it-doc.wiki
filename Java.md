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

### Cài đặt Java 8
* Run command
```
sudo apt install openjdk-8-jdk
```

### 4. Java 101
#### 1. Cú pháp Java
+ Đối tượng: Đối tượng có trạng thái và hành vi
+ Lớp: Một lớp có thể được định nghĩa như một bản thiết kế, mẫu mà có thể mô tả các trạng thái, hành vi của các đối tượng
+ Biến: Mỗi đội tượng có một tập các biến duy nhất. Mỗi trạng của đối tượng được khởi tạo bởi các giá trị và gán với những biến
+ Tên Class: Tất cả tên class trong Java nên viết hoa chữ cái đầu tiên và là một danh từ
+ Tên Interface: Nên bắt đầu bằng một chữ hoa và là một tính từ, ví dụ: Runnable,ActionListencer...
+ Tên biến: Nên bắt đầu với chữ thường
+ Tên package: Nên bắt đầu với chữ thường
+ Tên hằng: Nên bắt đầu với chữ hoa
+ Tên file: Gần giống tên class
+ Định danh (Identigfer)
  * Tất cả các idenfier nên bắt đầu với một chữ cái (A tới Z hoặc a tới z), ký tự ($) hoặc ký tự gạch dưới(_)
  * Sau kí tự đầu tiên có thể là bất kỳ ký tự nào
  * Những key word trong Java không thể được sử dụng như một identifier
  * Các identifier phân biệt chữ hoa chữ thường
+ Modifier trong Java
  * Access Modifier: Bao gồm default, public, protected, private
  * Non-access Modifier: Bao gôm final, abstract, strictfp
+ Biến trong Java
  * Biến local
  * Biến của class (biến static)
  * Biến đối tượng (không phải biến static)
+ Mảng trong Java: Mảng là đối tượng lưu trữ nhiều biến với chung một kiểu dữ liệu
+ Java Enums: Các biến trong danh sách được liệt kê gọi là enums

### 5. Change Java
+ Run command
```
$ sudo update-alternatives --config java
```



