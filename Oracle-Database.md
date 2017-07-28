### 1. Giới thiệu về Oracle Database
Oracle Database là một cơ sở dữ liệu có quan hệ

### 2. Oracle Tables
#### 2.1. Oracle Create Table
+ Syntax : 
```
CREATE TABLE table_name  
(   
  column_1 datatype [ NULL | NOT NULL ],  
  column_2 datatype [ NULL | NOT NULL ],  
  ...  
  column_n datatype [ NULL | NOT NULL ]  
);  
```

+ Ex : 
```
CREATE TABLE customers  
( customer_id number(10) NOT NULL,  
  customer_name varchar2(50) NOT NULL,  
  city varchar2(50)  
); 
```
+ **customer_id**: Có kiểu dữ liệu **number**, có tối đa 10 ký tự và giá trị của mặc định của nó không được null
+ **customer_name**: Có kiểu dữ liệu là varchar2, có tối đa 50 ký tự và giá trị mặc định của nó không được null
+ **city**: Có kiểu dữ liệu là varchar2, có tối đa 50 ký tự và có giá trị mặc định là **null**

+ Ex with primary key
```
CREATE TABLE customers  
( customer_id number(10) NOT NULL,  
  customer_name varchar2(50) NOT NULL,  
  city varchar2(50),  
  CONSTRAINT customers_pk PRIMARY KEY (customer_id)  
);  
```
#### 2.2. Create Table as
+ Clone data từ bảng hiện tại ra bảng mới
Syntax:
```
CREATE TABLE new_table  
AS (SELECT * FROM old_table); 
```
+ Create Table Example: copying all columns of another table
```
CREATE TABLE newcustomers  
AS (SELECT *   FROM customers  WHERE customer_id < 5000);
```
+ Create Table Example: copying selected columns of another table
```
CREATE TABLE new_table  
  AS (SELECT column_1, column2, ... column_n  
      FROM old_table); 
```
+ Create Table Example: copying selected columns from multiple tables
```
CREATE TABLE new_table  
AS (SELECT column_1, column2, ... column_n  
    FROM old_table_1, old_table_2, ... old_table_n); 
```
#### 2.3. Alter Table
+ Lệnh này trong Oracle cho phép thêm, sửa, xóa một cột
+ Add column in a table
```
ALTER TABLE table_name  
  ADD column_name datatype(length);
```
+ Add multiple columns
```
ALTER TABLE table_name  
  ADD (column_1 datatype(length),  
       column_2 datatype(length),  
       ...  
       column_n datatype(length));
```
+ Edit column of a table
```
ALTER TABLE customers  
  MODIFY customer_name varchar2(100) not null; 
```
+ Edit multiple columns of a table
```
ALTER TABLE customers  
  MODIFY (customer_name varchar2(100) not null,  
          city varchar2(100));
```
+ Drop column of a table
```
ALTER TABLE customers  
  DROP COLUMN customer_name;  
```
+ Rename column of a table
```
ALTER TABLE customers  
 RENAME COLUMN customer_name to cname; 
```
+ Rename table
```
ALTER TABLE customers  
RENAME TO retailers;
```

#### 2.4. Drop Table
+ Drop Table
```
DROP TABLE customers;
```
+ Drop Table with **PURGE**: Xóa tất cả những gì có quan hệ với bảng cần xóa
```
DROP TABLE customers PURGE  
```
#### 2.5. Global Temp Tables 
+ Bảng tạm cũng có thể coi như một bảng nhưng nó sẽ không có khóa ngoại đến các bảng khác
+ Syntax:
```
CREATE GLOBAL TEMPORARY TABLE students  
( student_id numeric(10) NOT NULL,  
  student_name varchar2(50) NOT NULL,  
  student_address varchar2(50)  
);  
```
#### 2.6. Local temporary Tables
+ Có thể được ra trong một phiên làm việc
VD: Khi chúng ta có nhiều truy cập vào một data thì chúng ta có thể tạo ra một bảng tạm và nó sẽ bị xóa đi khi
chúng ta ngắt kết nối. Hay là quá trình đợi update data trên table
+ Syntax:
```
DECLARE LOCAL TEMPORARY TABLE table_name  
( column1 datatype [ NULL | NOT NULL ],  
  column2 datatype [ NULL | NOT NULL ],  
  ...  
  column_n datatype [ NULL | NOT NULL ]  
);  
```
### 3.

### Tham khảo
+ https://www.javatpoint.com/oracle-tutorial
