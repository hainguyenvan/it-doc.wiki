### 1. PostgreSql 101
+ Kiểm tra version PostgreSql
```
$ psql -V
```
+ Cài đăt PostgreSql
```
$ sudo apt-get install pgadmin3
or
$ sudo apt-get install pgadmin4
```
+ Tạo data base
```
$ sudo -i -u postgers
$ createdb mydb
```
+ Xóa data base
```
$ sudo -i -u postgres
$ dropdb mydb
```
+ Đăng vào data base
```
$ sudo -i -u postgres
$ psql mydb
```
+ Thoát khỏi đăng nhập trong data base
```
\q
```
+ Tạo bảng trong PostgreSql
```
CREATE TABLE SBPLN(
   HOUSE_CODE VARCHAR(3)  NOT NULL,
   COMPANY_CODE VARCHAR(20) NOT NULL,
   BP_NUMBER VARCHAR(20) NOT NULL,
   BP_COUNT VARCHAR(4) NOT NULL,
   ADD_DATE  VARCHAR(8),
   ADD_TIME  VARCHAR(6),
   ADD_USER_ID VARCHAR(20),
   CHANGE_DATE VARCHAR(8),
   CHANGE_TIME VARCHAR(6),
   CHANGE_USER_ID VARCHAR(20),
   DEL_FLAG VARCHAR(1),
   PLANT_CODE VARCHAR(20),
   STR_CODE VARCHAR(20),
   SELLER_CODE VARCHAR(20),
   MATERIAL_NUMBER VARCHAR(50),
   DESCRIPTION_LOC VARCHAR(1000),
   SPECIFICATION VARCHAR(1000),
   GR_DATE VARCHAR(8),
   GR_TYPE VARCHAR(1),
   BP_STATUS VARCHAR(1),
   UNIT_MEASURE VARCHAR(10),
   GR_QTY INTEGER,
   GR_USER_ID VARCHAR(20),
   PRIMARY KEY(HOUSE_CODE,COMPANY_CODE,BP_NUMBER,BP_COUNT)
);
```
+ Insert dữ liệu vào bảng
```
INSERT INTO SBPLN (HOUSE_CODE,COMPANY_CODE,BP_NUMBER,BP_COUNT) VALUES ('4', '4','4', '4');
```
+ Xóa bảng
```
DROP TABLE TABLE_NAME;
```

### 2. Một số kiểu dữ liệu trong PostgreSql
+ varchar(80): Có thể lưu được một chuỗi có tối đa 80 ký tự
+ int: Kiểu dữ liệu số nguyên
+ real: Kiểu dữ liệu dấu phẩy động: float,...
+ point: Yêu cầu một cặp tọa độ đầu vào: (19.00,12.00)

### 3. Thêm tài khoản login trong PostgresSql
+ Thêm người dùng linux
```
# adduser USER1
# passwd USER1
```
+ Đăng nhập vào PostgreSql
```
# su - postgres
```
+ Kết nối đến một database Server
```
# psql template1
```
+ Thêm người dùng PostgreSql
```
template1=# CREATE USER USER1 WITH PASSWORD 'USER1';
```
+ Tham khảo: https://www.cyberciti.biz/faq/howto-add-postgresql-user-account/
### 5. Cấu hình PostgresSql để kết nối với bên ngoài\
+ Thêm cấu hình vào file **/etc/postgresql/9.6/main/postgresql.conf**
```
listen_addresses = '*'
```
+ Thêm cấu hình sau vào file **/etc/postgresql/9.6/main/pg_hba.conf**. Nó cho phép tất cả user có thể truy caaphj vào database với mật khẩu đã bị mã hóa đi.
```
# TYPE DATABASE USER CIDR-ADDRESS  METHOD
host  all  all 0.0.0.0/0 md5
```
+ Restart PostgresSql
```
$ sudo service postgresql restart
```
### 6. Cấp quyền tạo database cho một user
```
$ sudo -i -u postgers
ALTER USER USER_NAME CREATEDB;
```
### 7. PostgreSql 101
+ Sử dụng kiểu chkpass trong postgre
```
$ sudo -i -u postgres
$ psql NAME_DATABASE
mapartment=# CREATE EXTENSION chkpass;
```
+ Sử dụng uuid
```
$ sudo -i -u postgres
$ psql NAME_DATABASE
mapartment=# CREATE EXTENSION pgcrypto;
```
### 8. Clause
+ LIKE 'Pa%': Tìm kiếm tất cả các từ bắt đầu bằng **Pa*8
```
testdb=# SELECT * FROM COMPANY WHERE NAME LIKE 'Pa%';
```
+ IN ( 25, 27 ):  Tìm trong khoảng
```
testdb=# SELECT * FROM COMPANY WHERE AGE IN ( 25, 27 );
```
+ NOT IN ( 25, 27 ): Tìm ngoài khoảng
```
testdb=# SELECT * FROM COMPANY WHERE AGE NOT IN ( 25, 27 );
```
+ BETWEEN 25 AND 27: Tìm trong khoảng (25, 27)
```
testdb=# SELECT * FROM COMPANY WHERE AGE BETWEEN 25 AND 27;
```
+ 
### 4. Cài đặt PostgreSQL trên Ubuntu
+ https://www.postgresql.org/download/linux/ubuntu/