
### 1.Hướng dẫn cài đặt python
#### Cài đặt trên Ubuntu
+ Chạy câu lênh sau:
```
sudo add-apt-repository ppa:fkrull/deadsnakes
sudo apt-get update
sudo apt-get install python2.7
```
+ Kiểm tra version python trên máy
```
python --version
```

### 2.Chương trình "Hello Word"
+ Chạy câu lệnh sau 
```
python
a="Hello Python"
a
```

### 3.Cú pháp của python
#### Khia báo biến 
```
a = 1
a = 1

a = 'Hello World'

a = [1, 2, 3]

a = [1.2,'Hello', 2,'W']
```
#### Toán tử số học 
+ Phép cộng : +
+ Phép nhân : *
+ Phép chia : /
+ Phép trừ : -
+ Phép chia lấy phần dư : %

#### Boolean và toán tử logic
+ Giá trị đúng và sai tương ứng là **TRUE** và **FALSE**
+ **and** phép tính logic và (**AND**)
+ **or** phép tính logic hoặc (**OR**)
+ Một số phép so sánh thông thường như < (bé hơn), <= (bé hơn hoặc bằng), > (lớn hơn), >= (lớn hơn hoặc bằng), == (bằng), != (khác) để so sánh 2 giá trị.
+ Hỗ trợ một số dạng kép 
```
x = 2
1 < x < 3 # True
10 < x < 20 # False
3 > x <= 2 # True
2 == x < 4 # True
```
+ Toán tử kiểm tra phần tử trong một tập hợp: - **in** kiểm tra có tồn tại - **not in** kiểm không tồn tại
```
'good' in 'this is a greate example' # False
'good' not in 'this is a greate example' # True
```

### 4.Cấu trúc điều khiển 
#### Cấu trúc if ... else if....
```
if condition1 :
   indentedStatementBlockForTrueCondition1
elif condition2 :
   indentedStatementBlockForFirstTrueCondition2
elif condition3 :
   indentedStatementBlockForFirstTrueCondition3
elif condition4 :
   indentedStatementBlockForFirstTrueCondition4
else:
   indentedStatementBlockForEachConditionFalse
```

#### Switch...case
+ Python không có cấu trúc **switch ...case**

#### For...in
```
for iterating_var in sequence:
   statements(s)
```
#### While
```
while expression:
  statement(s)
```

### 5.Hàm
+ Khai báo hàm theo cú pháp
```
def functionname(param, param2,..):
   statements(s)
```
+ Hàm nếu không trả dữ liệu thì mặc định sẽ trả về giá trị **None**
+ Cách gọi hàm 
```
functionname(param, param2,....)
```
+ Hàm có hỗ trợ giá trị mặc định cho tham số khi không truyền vào
+ **Ví dụ**
```
def plus(c, d = 10):
   return (c+d)

plus(2)
(kết quả trả về là 12)
```
+ Một khác biệt trong cách gọi hàm của Python so với PHP là chúng ta có thể thay đổi thứ tự tham số truyền vào bằng cách đặt tên tham số khi gọi hàm. Ví dụ ta có thể gọi hàm 
+ **Ví dụ**
```
sum(a,b) ở ví dụ trên bằng cách truyền tham số b trước a
như sau:
sum(b = 1, a = 10)
```

### 6.Xử lý chuỗi
+ Một chuỗi có thể định nghĩa theo dấu " hay '
```
str1 = "Hello"
str2 = 'world'
```
+ Có thể truy xuất từng ký tự trong một chuỗi theo hình thức index, ví dụ: str1[0] , str1[1] ...
+ Có thể sử dụng 3 dấu nháy (đôi hoặc đơn) để khai báo chuỗi trên nhiều dòng. 
+ **Ví dụ**
```
paragraph = """This is line 1
This is line 2
This is line 3"""
```
#### Nối chuỗi 
+ Có thể tạo một chuỗi dài từ việc nối các chuỗi lại theo cú pháp:
```
str = str1 + " " + str2
```
#### Trích xuất chuỗi con 
+ Có thể tạo các chuỗi con thông qua toán tử lấy khoản [start:end] (range). Mặc định start là từ vị trí đầu chuỗi ( 0 ) và end là đến vị trí cuối chuỗi. 
+ **Ví dụ:**
```
str = 'Hello world'
print str[0:4]
(Hiển thị "Hell")
print str[:4]
(Hiển thị "Hell")
print str[-3:]
(Hiển thị "rld")
print str[6:-3]
(Hiển thị "wo")
```
#### Lấy độ dài chuỗi 
+ Sử dụng hàm len(...) để trả về độ dài của chuỗi. 
+ **Ví dụ:**
```
count = len("Hello world")
(count có giá trị 11)
```
#### Tìm và thay thế nội dung
+ Có thể tìm và thay thế trong chuỗi bằng cách gọi phương thức replace(search, replace[, max]) của một chuỗi.
**Ví dụ:**
```
str = 'Hello world'
newstr = str.replace('Hello','Bye')
print newstr
(Sẽ hiển thị chuỗi "Bye world" trên màn hình)
```
#### Tìm vị trí chuỗi con 
+ Có thể tìm vị trí của một chuỗi con trong chuỗi lớn bằng cách gọi phương thức find(str, beg=0 end=len(string)) . Bắt đầu là vị trí 0 , nếu không tìm ra thì trả về -1
```
str = 'Hello world'
print str.find('world')
(hiển thị 6)
print str.find('Bye');
(hiển thị -1)
```
+ Hàm find() sẽ tìm theo thứ tự từ trái qua phải của chuỗi,tức là từ lần xuất hiện đầu tiên. Có thể dùng hàm rfind() để tìm theo vị trí từ cuối chuỗi về phía trước.

#### Tách chuỗi 
+ Có thể tách chuỗi dựa theo một chuỗi delimeter bằng cách gọi phương thức **split(str="", num=string.count(str))**
+ **Ví dụ:**
```
str = 'Hello world'
print str.split(' ')
(Trả về một mảng có 2 phần tử là 2 chuỗi "Hello" và "world")
```
+ Có thể sử dụng hàm splitlines() để tách chuỗi theo từng hàng và loại bỏ ký tự **NEWLINE.**

#### Trim ký tự khoẳng trắng
+ Có thể loại bỏ các ký tự (mặc định là ký tự khoảng trắng) trước và sau một chuỗi, bằng cách gọi các phương thức sau:
  + **strip([chars])** : loại bỏ trước và sau chuỗi
  + **lstrip([chars])** : loại bỏ phía trước chuỗi
  + **rstrip([chars])** : loại bỏ phía sau chuỗi
#### Một số hàm xử lý chuỗi 
+ **isnumeric()** : Kiểm tra một chuỗi có phải là chuỗi số
+ **lower()** : Chuyển chuỗi hết thành chữ thường
+ **upper()** : Chuyển chuỗi hết thành chữ HOA

### 7.List
