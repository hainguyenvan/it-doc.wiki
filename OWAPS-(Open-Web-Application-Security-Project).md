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
### 2. 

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

