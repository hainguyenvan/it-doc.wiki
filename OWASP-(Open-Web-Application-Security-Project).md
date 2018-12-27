## 1. Một số trang web thực hành
* http://www.slavehack.com/
* http://demo.testfire.net/
* http://zero.webappsecurity.com/
* http://testhtml
* http://vulnweb.com
* http://testphp.vulnweb.com/
* http://testasp.vulnweb.com/
* http://testaspnet.vulnweb.com/
* http://crackme.cenzic.com/kelev/view/home.php
* http://google-gruyere.appspot.com/
* https://www.root-me.org/?lang=en
* https://hackyourselffirst.troyhunt.com/

## 2. Tài liệu tham khảo
* The Web Application Hacker's Handbook: Finding and Exploiting Security 
* Flaws The Tangled Web: A Guide to Securing Modern Web Applications

## 3. Một số thuật ngữ
* Risk: Không được coi là một bug mà nó được coi là một rủi do có thể xảy ra.
* OWAPS: Open Web Application Security Project cung cấp các rủi do bảo mật

## 4. Công cụ
* Format dữ liệu hiển thị: http://www.planetb.ca/syntax-highlight-word?fbclid=IwAR3NYVCS2kmcpnBD6vB2gkAvDzzJ19Wx0U_mYqEmpSxGhZK9G14xf-WhIqo
* Công cụ để test: https://portswigger.net/burp/communitydownload

## 5. Các lỗi bảo mật hay gặp
### 1. Injection
* **Bypass**: Đây là một lỗi phổ biến hay gặp nhất. Hacker sẽ làm giả một request form và sau đó gửi lên cho server
* **Lộ thông tin của server**: Phiên bản web server, phiên bản php version
### 2. Broken Authentication
* Hệ thống cần giới hạn số lần cho phép đăng nhập sai thông tin (thông thường thì là 10-15 lần đăng nhập)
* Mật khẩu đặt quá yếu (Yêu cầu cần chứa các ký tự đặc biệt)
* Mật khẩu lên được mã hóa ở trong cở sở dữ liệu (kiểm tra bằng cách truy vấn trong cơ sơ dữ liệu)
* Session ID or Token không nên được hiển thị trên URL (các thông tin nhạy cảm thì không lên hiển thị trên URL)
* Session ID ở các phiên làm việc khác nhau thì không được trùng nhau
* Sau khi logout thì phải xóa session ở cả server và client
* Session ID không được quá ngắn
* Mật khẩu không nên lưu ở dạng clear text
* Khi thay đổi mật thì mật khẩu mới không được trùng với mật khẩu cũ
* Khi trả về kết quả đăng nhập failure thì không nên hiển thị chi tiết sai ở phần nào (Chỉ nên dùng những thông báo ở mức chung nhất: Email/Password không đúng)
### 3. SQL Injection
* Đối với test case này thì sẽ chỉ cần test để biết có Inject được SQL vào hay không.
```
Thêm 1'
```
* Nếu dùng GET thì có thể inject trực tiếp trên URL
* Nếu dùng POST thì inject ở mức request
* Danh sách các mật khẩu hay dùng: https://github.com/hainguyenvan/SecLists
* Danh sách các ký tự đặc biệt:https://drive.google.com/file/d/1T85EYh0MaRzhk9T8AwUnS0Vx8rKCxdZ8/view?usp=sharing
##### Tham khảo
* https://sangbui.com/blind-sql-injection-at-testphp-vulnweb-com/

##### Tham khảo
* https://www.evernote.com/client/snv?noteGuid=97beec30-5b53-4178-a047-1f5aa207291b&noteKey=6f04a2a4619358e6&sn=https%3A%2F%2Fwww.evernote.com%2Fshard%2Fs413%2Fsh%2F97beec30-5b53-4178-a047-1f5aa207291b%2F6f04a2a4619358e6&title=Broken%2BAuthentication


## 6. LAB
### 1. Lab01 - Cách report một risk
* **Title**: Tên của risk
* **Detail**: Mô tả chi tiết risk
* **Security**: Mức độ ảnh hưởng của risk
* **Step**: Các bước để tái tạo lại risk
  ```
   1. Step1: Login
   2. Step2: Send form
   3. Step3: Check result
  ```
* **Request**:
  ```
   POST /sendFeedback.html HTTP/1.1  
   Host: zero.webappsecurity.com  
   User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:64.0) Gecko/20100101 Firefox/64.0  
   Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8  
   Accept-Language: en-US,en;q=0.5  
   Accept-Encoding: gzip, deflate  
   Referer: http://zero.webappsecurity.com/feedback.html  
   Content-Type: application/x-www-form-urlencoded  
   Content-Length: 71  
   Connection: close  
   Upgrade-Insecure-Requests: 1 
  ```
* **Response**
  ```
   HTTP/1.1 200 OK  
   Date: Thu, 13 Dec 2018 13:49:38 GMT  
   Server: Apache-Coyote/1.1  
   Access-Control-Allow-Origin: *  
   Cache-Control: no-cache, max-age=0, must-revalidate, no-store  
   Content-Type: text/html;charset=UTF-8  
   Content-Language: en-US  
   Connection: close  
   Content-Length: 6671 
  ```
* **Recommended**: Kết quả mong muốn
* **Screenshot**: Hình ảnh mô tả risk

