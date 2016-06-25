### 1.Giới thiệu NodeJS
+ Node.js là một Framework mạnh mẽ dựa trên nền tảng Google Chrome Javascript V8 Engine.
+ Node.js được dùng để phát triển các ứng dụng hướng nhiều đến I/O trên nền tảng web như Video Streaming Site, các ứng dụng Single-page App hay các ứng dụng web khác.
+ Node.js hoàn toàn mã nguồn mở, miễn phí và được sử dụng bởi hàng ngàn lập trình viên trên toàn thế giới.

### 2.Cài đặt NodeJS
#### Ubuntu
+ Chạy câu lệnh sau
```
sudo apt-get install nodejs
sudo apt-get install npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
```
+ Kiểm tra nodejs version
```
node -v
```
+ Kiểm tra npm version 
```
npm -v
```

### 3.Tạo một ứng dụng "Hello Word"
#### Tạo một ứng dụng "Hello Word" đầu tiên
+ Tạo một file "main.js" có nội dung như sau:
```
console.log("Demo NodeJs");
```
+ Chạy ứng dụng NodeJs
```
cd ROOT/main.js
node main.js
```
#### Tạo Server với NodeJs
+ Tạo một file "http.js" có nội dung sau
``` 
//Khai báo giao thức
var http = require("http");
http.createServer(function (request, response) {
   // Send the HTTP header 
   // HTTP Status: 200 : OK
   // Content Type: text/plain
   response.writeHead(200, {'Content-Type': 'text/plain'});
   // Send the response body as "Hello World"
   response.end('Hello World\n');
   //Mở cổng 8081 để cho clinet kết nối
}).listen(8081);
// Console will print the message
console.log('Server running at http://127.0.0.1:8081/');
```
+ Chạy file "http.js"
```
cd ROOT/http.js
node http.js
```
+ Kiểm tra trên trình duyệt với địa chỉ trên
```
http://127.0.0.1:8081/
```

### 4.Debug NodeJs
+ https://mattdesl.svbtle.com/debugging-nodejs-in-chrome-devtools
+ https://nodejs.org/api/debugger.html
#### 4.1.Debug NodeJs bằng devtool
+ Cài đặt đặt "devtool"
```
sudo npm install -g devtool
```
+ Debug NodeJs
```
devtool app.js
```
#### 4.2.Debug bằng "WebStorm"
+ Ngoài ra cũng có thể debug bằng "WebStorm"
  + https://www.jetbrains.com/webstorm/download/download-thanks.html

#### 4.3.Debug bằng teminal trên Ubuntu
+ Chạy câu lện sau để debug
```
node debug myscript.js
```
+ Chạy đến dòng tiếp theo 
```
debug> next
```
+ Truy nhập biến 
```
debug> repl
```
+ setBreakpoint()
```
sb(THAM_SO_1,THAM_SO_2)
```




### 5.NodeJs command line
+ Chạy câu lênh sau để vào command line của NodeJs
```
node
```
+ Code command line 
```
>1+1
```

### 6.Quản lý gói với "npm"
+ Cài đặt "npm"
```
sudo npm install npm -g
```
+ Kiểm tra phiên bản "npm"
```
npm -v
```
### 7.NodeJS
#### Assert 
+ assert(TRUE):Kiểm tra xem giá trị có bằng True hay không nếu là True thì khồng có lỗi còn không sẽ báo lỗi khi thực thi 
```
assert(True)
```
+ assert.deepEqual(value_1,value_2):Kiểm tra xem 2 giá trị có bằng nhau hay không,có thể kiểm tra 2 object
```
assert.deepEqual(value_1,value_2)
```
+ assert.equal(vaule_1,vaule_2):Kiểm tra xem 2 giá trị có bằng nhau hay không 
```
const assert = require('assert');
assert.equal(1, 1);
  // OK, 1 == 1
assert.equal(1, '1');
  // OK, 1 == '1'
assert.equal(1, 2);
  // AssertionError: 1 == 2
assert.equal({a: {b: 1}}, {a: {b: 1}});
  //AssertionError: { a: { b: 1 } } == { a: { b: 1 } }
```
+ https://nodejs.org/dist/latest-v4.x/docs/api/assert.html

#### Buffer
+ https://nodejs.org/dist/latest-v4.x/docs/api/buffer.html

#### Addon C/C++
+ https://nodejs.org/dist/latest-v4.x/docs/api/addons.html









### Tham khảo
+ http://www.tutorialspoint.com/nodejs
