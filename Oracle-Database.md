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
### 3. Create View
+ Truy vấn dữ liệu trên Oracle
```
CREATE VIEW view_name AS  
SELECT columns  
FROM tables  
WHERE conditions;  
```
+ Update View
```
CREATE OR REPLACE VIEW view_name AS  
SELECT columns  
FROM table  
WHERE conditions;   
```
+ Drop View
```
DROP VIEW view_name;  
```
### 4. Oracle Query
#### 4.1. Select
+ Select Query
```
SELECT expressions  
FROM tables  
WHERE conditions;
```
#### 4.2. Insert
+ Syntax: (Inserting a single record using the Values keyword)
```
INSERT INTO table  
(column1, column2, ... column_n )  
VALUES  
(expression1, expression2, ... expression_n );
```
+ Syntax: (Inserting multiple records using a Select statement)
```
INSERT INTO table  
(column1, column2, ... column_n )  
SELECT expression1, expression2, ... expression_n  
FROM source_table  
WHERE conditions;  
```
+ Lấy về số lượng
```
SELECT count(*)  
FROM customers  
WHERE age > 20;
```
+ Insert all
```
INSERT ALL  
  INTO table_name (column1, column2, column_n) VALUES (expr1, expr2, expr_n)  
  INTO table_name(column1, column2, column_n) VALUES (expr1, expr2, expr_n)  
  INTO table_name (column1, column2, column_n) VALUES (expr1, expr2, expr_n)  
SELECT * FROM dual;
```
#### 4.3. Update
+ Syntax:
```
UPDATE table1  
SET column1 = (SELECT expression1  
               FROM table2  
               WHERE conditions)  
WHERE conditions;   
```
#### 4.4. Delete
+ Syntax:
```
DELETE FROM table_name  
WHERE conditions;   
```
#### 4.5. Truncate
+ Syntax:
```
TRUNCATE TABLE customers; 
```
### 5. Oracle Clauses
#### 5.1. Distinct
+ Xóa những dữ liệu trùng
+ Syntax:
```
SELECT DISTINCT expressions  
FROM tables  
WHERE conditions; 
```
#### 5.2. Order By
+ Lệnh này dùng để  sắp xếp 
+ Syntax:
```
SELECT expressions  
FROM tables  
WHERE conditions  
ORDER BY expression [ ASC | DESC ];   
```
+ ASC: Sắp xếp tăng dần
+ DESC: Sắp xếp giảm dần
#### 5.3. Group By
+ Nhóm nhiều trường dữ liệu lại thành một hoặc nhiều cột
+ Syntax:
```
SELECT expression1, expression2, ... expression_n,   
aggregate_function (aggregate_expression)  
FROM tables  
WHERE conditions  
GROUP BY expression1, expression2, ... expression_n;
```
#### 5.4. Having
+ Having sử dụng cùng với Group By để kiểm tra kết quả của lệnh Group By
có phù hợp với điều kiện mà Having đưa ra hay không 
+ Syntax:
```
SELECT expression1, expression2, ... expression_n,   
 aggregate_function (aggregate_expression)  
FROM tables  
WHERE conditions  
GROUP BY expression1, expression2, ... expression_n  
HAVING having_condition;  
```
### 6. Oracle Operators
#### 6.1. Union
+ Union là toán tử mà gộp 2 hay nhiều kết quả của câu truy vấn selector. Nó sẽ loại bỏ nhưng kết quả trùng nhau
+ Syntax:
```
SELECT expression1, expression2, ... expression_n  
FROM table1  
WHERE conditions  
UNION  
SELECT expression1, expression2, ... expression_n  
FROM table2  
WHERE conditions; 
```
+ Ex:
```
SELECT supplier_id, supplier_name  
FROM suppliers  
WHERE supplier_id <= 20  
UNION  
SELECT s_id, s_name  
FROM shopkeepers  
WHERE s_name = 'dhirubhai'  
ORDER BY 1;  
```
#### 6.2. Union All
+ Lệnh này cũng giống như Union All nhưng nó sẽ không xóa đi **duplicate rows**
+ Syntax:
```
SELECT expression1, expression2, ... expression_n  
FROM table1  
WHERE conditions  
UNION ALL  
SELECT expression1, expression2, ... expression_n  
FROM table2  
WHERE conditions; 
```
#### 6.3. Intersect
+ Lấy phần giao nhau
+ Syntax:
```
SELECT expression1, expression2, ... expression_n  
FROM table1  
WHERE conditions  
INTERSECT  
SELECT expression1, expression2, ... expression_n  
FROM table2  
WHERE conditions;
```
#### 6.4. Minus
+ Syntax:
```
SELECT expression1, expression2, ... expression_n  
FROM table1  
WHERE conditions  
MINUS  
SELECT expression1, expression2, ... expression_n  
FROM table2  
WHERE conditions;  
```
+ Phép toán này chỉ lấy phần data mà chỉ có trong table1 mà không có trong table2
### 7. Joins
+ Phép toán Joins sử dụng để gộp nhiều rows from của 2 hoặc nhiều bảng lại với nhau
#### 7.1. Inner Join
+ Syntax:
```
SELECT suppliers.supplier_id, suppliers.supplier_name, order1.order_number  
FROM suppliers   
INNER JOIN order1  
ON suppliers.supplier_id = order1.supplier_id; 
```
#### 7.2. Outer Join
+ Left Outer Join
```
SELECT columns  
FROM table1  
LEFT [OUTER] JOIN table2  
ON table1.column = table2.column;
```
+ Right Outer Join



### Tham khảo
+ https://www.javatpoint.com/oracle-tutorial
