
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
+ List trong Python là cấu trúc mảng và các phần tử có index có thứ tự. Không như PHP, key của một mảng có thể vừa là số, vừa là chuỗi (associated array).
+ Trong Python, muốn tạo một mảng có key là chuỗi thì sẽ sử dụng cấu trúc Dictionary.Một List được khai báo như
mảng trong JSON. Sử dụng [..] để khai báo một mảng.
+ **Ví dụ:**
```
numbers = [1, 2, 3, 4, 5]
names = ['Marry','Peter']
```
+ Có thể truy xuất từng phần tử của mảng bằng index, phần tử đầu tiên có thứ tự là 0 . 
+ **Ví dụ:**
```
print numbers[0]
(Hiển thị 1)
print numbers[-3]
(Hiển thị 3)
print names[1]
(Hiển thị 'Peter')
```
+ Để biết được số lượng phần tử của 1 List, có thể sử dụng hàm len(array) để lấy số lượng phần tử của mảng tham
số truyền vào.

#### Trích xuất mảng con
+ Tạo các mảng con thông qua toán tử lấy khoản [start:end] (range). Mặc định start là từ vị trí đầu chuỗi ( 0 ) và end là đến vị trí cuối chuỗi. 
+ **Ví dụ:**
```
numbers = ['a','b','c']
print numbers[:2]
(Hiển thị ['a','b'])
print numbers[-2:]
(Hiển thị ['c','d'])
```

#### Xóa một phần tử của mảng 
+ Có thể xóa một phần tử thông qua toán tử del . Thứ tự của các phần tử sẽ dịch chuyển tùy vào vị trí của phần tử bị xóa. 
+ **Ví dụ:**
```
numbers = [1, 2, 3, 4, 5]
del numbers[0]
print numbers
(Hiển thị [2, 3, 4, 5])
```
+ Bạn có thể xóa một khoản dựa vào toán tử lấy khoản [start:end] .
+ **Ví dụ:**
```
numbers = [1, 2, 3, 4, 5, 6, 7]
del numbers[2:4]
print numbers
(Hiển thị [1, 2, 5, 6, 7])
```

#### Nỗi hai mảng
+ Để nối hai mảng bạn có thể dùng dấu **+***

#### Thêm phần tử vào mảng
+ Thêm phần tử vào cuối mảng 
```
list.append(newvalue)
```

#### Lấy phần tử cuối cùng trong mảng 
+ Nếu muốn lấy phần tử cuối cùng của mảng ra khỏi mảng,có thể sử dụng phương thức list.pop() , sẽ trả về giá trị
của phần tử cuối cùng và mảng bây giờ sẽ không còn phần tử này.
```
numbers = [1, 2, 3]
mynumber = numbers.pop()
print mynumber
(Hiển thị 3)
print numbers
(Hiển thị [1, 2])
```

#### Tìm một giá trị trong mảng
+ Tìm vị trí (index) của một giá trị trong một mảng, có thể dùng phương thức list.index(obj) . Nếu tìm thấy sẽ trả về index của phần tử đầu tiên tìm thấy. Nếu không tìm thấy sẽ quăng Exception.
+ **Ví dụ:**
```
aList = [123,'xyz','zara','abc'];
print "Index for xyz : ", aList.index('xyz')
print "Index for zara : ", aList.index('zara')
Index for xyz : 1
Index for zara : 2
```

#### Đảo ngược mảng 
+ Để đảo ngược thứ tự các giá trị của một mảng, sử dụng phương thức list.reverse() . Phương thức này không trả
về kết quả mà thay đổi trực tiếp mảng list .
+ **Ví dụ:**
```
numbers = [1, 2, 3, 4]
numbers.reverse()
print numbers
(Hiển thị [4, 3, 2, 1])
```

#### Sắp xếp giá trị các phần tử
+ Để sắp xếp thứ tự của giá trị trong mảng, sử dụng phương thức list.sort([func]) để sắp xếp. Nếu tham số đầu
vào là hàm func không truyền vào thì mặc định là sắp xếp theo giá trị tăng dần. Phương thức này không trả về kết
quả mà thay đổi trực tiếp mảng list .

#### Tuple
+ Tuple cũng là một cấu trúc mảng, tương tự như cấu trúc List. Một số điểm khác nhau cơ bản là khai báo Tuple sử
dụng cặp dấu ngoặc (...) và một tuple đã được khai báo rồi thì không thay đổi được giá trị (immutable) và không hỗ trợ các phương thức như append() , pop()
+ Vẫn hỗ trợ các cách để truy xuất phần tử giống List như là truy xuất theo index, range, tìm kiếm...

#### Dictionary
+ Dictionary cũng là một cấu trúc mảng, nhưng các phần tử bao gồm key và value. Nếu bạn có biết JSON thì cấu trúc Dictionary tương tự như một object json. Một Dictionary được khai báo bằng cặp dấu ngoặc {...} .
+ **Ví dụ:**
```
point = {'x': 1,'y': 2}
```
+ Truy xuất một giá trị dựa vào key của đối tượng.
+ Để thêm một phần tử vào đối tượng đã khai báo, sử dụng cấu trúc dict[key] = value
+ Một số hàm, phương thức thông dụng:
  + dict.clear() : Xóa toàn bộ dữ liệu bên trong đối tượng
  + dict.copy() : Trả về một bản copy của đối tượng
  + dict.fromkeys(seq[, value]) : Tạo một đối tượng với danh sách key từ seq và nếu có truyền value thì lấy đó       làm giá trị cho các phần tử.
  + dict.has_key(key) : kiểm tra một key có tồn tại trong đối tượng hay không. 
  + dict.keys() : Trả về một List chứa các key
  + dict.values() : Trả về một List chứa các value

### 8.Phân chia module
+ Việc phân chia module để tiện cho việc quản lý và sử dụng lại được các thành phần của hệ thống 

#### Các loại module 
+ Viết bằng Python: có phần mở rộng là .py
+ Các thư viện liên kết động: có phần mở rộng là .dll ,.pyd , .so , .sl ,...
+ C-Module liên kết với trình phiên dịch.

#### Cách import module trong pyhton 
+ File python cùng cấp với nhau thì import
```
import mymath
```
+ Nếu file python nằm ở các package khác nhau thì import 
```
import mypack.mymodule1
```

### 9.Class trong python 
#### Khia báo một class 
+ Khai báo một class 
```
class myclass([parentclass]):
   assignments
   def __init__(self):
     statements
   def method():
     statements
   def method2():
     statements
```
#### Kế thừa trong python 
+ **Xét ví dụ sau**
```
class animal():

name = ''
name = ''
age = 0
def __init__(self, name = ''
  self.name = name
  self.age = age
def show(self):
  print 'My name is '

def run(self):
  print 'Animal is running...'

def go(self):
  print 'Animal is going...'

class dog(animal):

def run(self):
  print 'Dog is running...'

myanimal = animal()
myanimal.show()
myanimal.run()
myanimal.go()
mydog = dog('Lucy')
mydog.show()
mydog.run()
mydog.go()
````
+ **Trong ví dụ trên**
  + animal và dog là 2 class. Trong đó class dog kế thừa từ class cha là animal nên sẽ có các phương thức của class animal
  + name và age là thuộc tính (Attribute) của class.
  + Phương thức __init__(self) là hàm tạo của class.Hàm này sẽ được gọi mỗi khi có một object mới được tạo (từ một class), gọi là quá trình tạo instance.
  + show() , run() và go() là 2 phương thức của 2 class.Khi khai báo phương thức có kèm tham số self dùng để truy cập ngược lại object đang gọi. Lúc gọi phương thức thì không cần truyền tham số này.
  + Phương thức run() của class dog gọi là override của phương thức run() của class animal .

### 10.Thao tác với file trên python 
#### Mở file 
+ Các lệnh 
```
fh = open(filepath, mode)
```
+ Trong đó, filepath là đường dẫn của file sẽ mở và mode là chế độ để mở. Có một số chế độ là:
  + r : mở để đọc nội dung (mặc định) 
  + w : mở để ghi nội dung
  + a : mở để ghi thêm nội dung vào cuối file.
  + r+ : mở để đọc và ghi. Con trỏ nằm ở đầu file.
  + w+ : mở để đọc và ghi. Ghi đè nếu file đã tồn tại, nếu file chưa tồn tại thì tạo file mới để ghi.
  + a+ : mở để đọc và thêm vào cuối file. Con trỏ nằm ở cuối file. Nếu file chưa tồn tại thì tạo file mới để ghi.

#### Đọc nội dung từ file 
+ Sau khi file đã mở ở chế độ đọc thì gọi phương thức read([count]) để trả về toàn bộ nội dung của file.
+ **Ví dụ:**
```
f1 = open('test.txt','r')
data = f1.read()
```
+ Hàm read() có nhận một tham số là số lượng byte muốn đọc. Nếu không truyền vào thì sẽ đọc hết nội dung của file.

#### Ghi nội dung vào file 
+ Nếu file được mở ở chế độ có thể ghi thì có thể dùng phương thức write() để ghi một nội dung vào file.
+** Ví dụ:**
```
f2 = open('access_log','a+')
f2.write('Attack detected')
```

#### Đóng file đã mở 
+ Sau khi hoàn tất các thao tác đọc ghi file thì gọi phương thức close() để đóng file đã mở
```
f.close()
```

#### Đổi tên file 
+ Sử dụng phương thức os.rename(old, new) để đổi tên một file.
```
file.remame("name","new_name")
```

#### Xóa file hỏi hệ thống 
+ Xóa file sử dụng phương thức os.remove(file) để xóa một file khỏi hệ thống 
```
import os 
os.remove('test.txt')
```

### 11.Thao tác với thư mục 
#### Tạo thư mục 
+ Sử dụng phương thức os.mkdir(dir) để tạo thư mục. 
```
import os
os.mkdir('test')
```

#### Xóa thư mục 
+ Sử dụng phương thức os.rmdir(dir) để xóa một thư mục.
```
import os
os.rmdir('test')
```

#### Đọc nội dung trong thư mục 
+ Sử dụng phương thức os.listdir(dir) để lấy danh sách tập tin, thư mục của thư mục dir . Khi gọi sẽ trả về một mảng danh sách các tập tin, thư mục. 

```
import os
allfiles = os.listdir('/root/downloads')
print allfiles
```

#### Module os
+ Module os là một module có nhiều phương thức hữu ích trong việc làm việc với các file và directory, như:
  + os.chdir(path) : đổi thư mục hiện hành
  + os.getcwd() : trả về thư mục hiện hành
  + os.chmod(path, mode) : CHMOD một đường dẫn
  + os.chown(path, uid, gid) : CHOWN một đường dẫn
  + os.makedirs(path[, mode]) : tạo đường dẫn (có recursive)
  + os.removedirs(path) : xóa một đường dẫn (có recursive)

#### Module os.path
+ Module os.path hỗ trợ các phương thức giúp thao tác nhanh chóng và thuận tiện hơn trên đường dẫn.
  + os.path.exists(path) : kiểm tra 1 đường dẫn có tồn tại hay không
  + os.path.getsize(path) : lấy file size (byte)
  + os.path.isfile(path) : kiểm tra xem có phải là một file thông thường
  + os.path.isdir(path) : kiểm tra xem có phải là một thư mục
  + os.path.dirname(path) : trả về tên thư mục của path
  + os.path.getatime(path) : trả về thời gian truy cập mới nhất
  + os.path.getmtime(path) : trả về thời gian chỉnh sửa cuối cùng
  + os.path.getctime(path) : trả về thời gian chỉnh sửa cuối của metadata trên một số hệ thống. Hoặc trả về thời gian tạo file trên Windows.

