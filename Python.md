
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

