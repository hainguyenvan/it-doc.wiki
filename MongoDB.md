## 1.Hướng dẫn cài đặt mongo(Ubuntu 15.04) 
+ Tham khảo
  + https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
+ Cài đặt mongoDB
```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/debian wheezy/mongodb-org/3.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
```
+ Kiểm tra version mongo
```
mongod --version
```

## 2.Tìm hiểu về mongodb
### 2.1.Data modeling
+ Dữ liệu trong MongoDB có một Schema linh động. Các Document trong cùng Collection không cần thiết phải có cùng tập hợp các trường hoặc cấu trúc, và các trường chung trong các Document của Collection có thể giữ các kiểu dữ liệu khác nhau
+ Collection trong mongo như như là table trong cớ sở dữ liệu có quan hệ - Một số chú ý trong khi thiết kế Schema trong MongoDB
+ Thiết kế Schema của bạn theo yêu cầu của người dùng.
+ Tổ hợp các đối tượng vào trong một Document nếu bạn sẽ sử dụng các đối tượng đó cùng nhau. Nếu không, bạn nên phân biệt chúng (nhưng đảm bảo là không cần thiết sử dụng các Join).
+ Sao dữ liệu (nhưng có giới hạn) bởi vì không gian trên đĩa không là gì khi so sánh với thời gian tính toán.
+ Thực hiện Join trong khi ghi, đừng thực hiện trong khi đọc.
+ Tối ưu hóa Schema của bạn với các trường hợp thường xuyên sử dụng.
+ Thực hiện Aggregation phức tạp trong Schema đó.

### 2.2.Một số lệnh cơ bản trên mongodb
+ Lệnh start mongo
```
sudo service mongod start
```
+ Lênh lệnh kiểm tra trạng thái mongo
```
service mongod status
```
+ Lệnh mongo shell
```
mongo
```
+ Lệnh kiểm tra trạng thái mongo đang làm việc
``` 
db
```

### 2.3.Một số lệnh thao tác trên mongo
#### Lệnh use trong MongoDB
+ Lệnh use DATABASE_NAME trong MongoDB được sử dụng để tạo cơ sở dữ liệu. Lệnh này sẽ tạo một cơ sở dữ liệu mới, nếu nó chưa tồn tài, nếu không thì, lệnh này sẽ trả về cơ sở dữ liệu đang tồn tại.
+ Cú pháp
```
use DATABASE_NAME
```
+ Ví dụ 
Nếu bạn muốn tạo một cơ sở dữ liệu có tên là mydb, bạn sử dụng lệnh use DATABASE như sau:
```
use mydb
switched to db mydb
```
+ Cơ sở dữ liệu mydb đã được tạo của bạn không có trong danh sách này. Để hiển thị nó, bạn cần chèn ít nhất một Collection vào trong đó.
```
db.movie.insert({"name":"tutorials point"})
show dbs
local      0.78125GB
mydb       0.23012GB
test       0.23012GB
```
+ Trong MongoDB, cơ sở dữ liệu mặc định là test. Nếu bạn đã không tạo bất kỳ cơ sở dữ liệu nào, thì các Collection sẽ được lưu giữ trong test.

#### Phương thức dropDatabase() trong MongoDB
+ Lệnh db.dropDatabase() trong MongoDB được sử dụng để xóa một cơ sở dữ liệu đang tồn tại.
+ Cú pháp
```
db.dropDatabase()
```
+ Lệnh này sẽ xóa cơ sở dữ liệu đã chọn. Nếu bạn không chọn bất kỳ cơ sở dữ liệu nào, thì nó sẽ xóa cơ sở dữ liệu mặc định test.
+ Ví dụ
Đầu tiên, bạn kiểm tra danh sách các cơ sở dữ liệu có sẵn bởi sử dụng lệnh show dbs.
```
show dbs
local      0.78125GB
mydb       0.23012GB
test       0.23012GB
```
Nếu bạn muốn xóa cơ sở dữ liệu mới mydb, thì lệnh dropDatabase() sẽ là như sau:
```
use mydb
db.dropDatabase()
```
Bây giờ, thử kiểm tra danh sách các cơ sở dữ liệu.
```
show dbs
local      0.78125GB
test       0.23012GB
```

#### Phương thức createCollection() trong MongoDB
+ Phương thức db.createCollection(name, options) trong MongoDB được sử dụng để tạo Collection.
+ Cú pháp
```
db.createCollection(name, options)
```
+ Trong lệnh trên, name là tên của Collection. Options là một Document và được sử dụng để xác định cấu hình cho Collection.
+ Ví dụ
Cú pháp cơ bản của phương thức createCollection() mà không có các options là như sau:
```
use test
switched to db test
db.createCollection("mycollection")
{ "ok" : 1 }
```
Bạn có thể kiểm tra Collection đã tạo bởi sử dụng lệnh show collections như sau:
```
show collections
mycollection
system.indexes
```
Các ví dụ sau minh họa cú pháp của phương thức createCollection() với một số options quan trọng.
```
db.createCollection("mycol", { capped : true, autoIndexID : true, size : 6142800, max : 10000 } )
{ "ok" : 1 }
```
+ Trong MongoDB, bạn không cần tạo Collection. MongoDB tạo Collection một cách tự động, khi bạn chèn một số Document.
```
db.tutorialspoint.insert({"name" : "tutorialspoint"})
show collections
mycol
mycollection
system.indexes
tutorialspoint
```

#### Xóa collection
+ Phương thức drop() trong MongoDB
+ Phương thức db.collection.drop() trong MongoDB được sử dụng để xóa một Collection từ cơ sở dữ liệu.
+ Cú pháp
```
db.COLLECTION_NAME.drop()
```
+ Ví dụ
Đầu tiên, bạn kiểm tra các Collection có sẵn bên trong cơ sở dữ liệu mydb.
```
use mydb
switched to db mydb
show collections
mycol
mycollection
system.indexes
tutorialspoint
```
+ Bây giờ, bạn xóa Collection với tên mycollection như sau:
```db.mycollection.drop()
```
+ Sau đó, kiểm tra lần nữa các Collection bên trong cơ sở dữ liệu:
```
show collections
mycol
system.indexes
tutorialspoint
```
+ Phương thức drop() sẽ trả về true, nếu Collection đã chọn bị xóa thành công, nếu không, nó sẽ trả về false.

#### Kiểu dữ liệu trong mongodb
+ MongoDB hỗ trợ nhiều kiểu dữ liệu được liệt kê dưới đây:
  + Chuỗi: Đây là kiểu dữ liệu được sử dụng phổ biến nhất để lưu giữ dữ liệu. Chuỗi trong MongoDB phải là UTF-8 hợp lệ.
  + Số nguyên: Kiểu dữ liệu này được sử dụng để lưu một giá trị số. Số nguyên có thể là 32 bit hoặc 64 bit phụ thuộc vào Server của bạn.
  + Boolean: Kiểu dữ liệu này được sử dụng để lưu giữ một giá trị Boolean (true/false).
  + Double: Kiểu dữ liệu này được sử dụng để lưu các giá trị số thực dấu chấm động.
Min/ Max keys: Kiểu dữ liệu này được sử dụng để so sánh một giá trị với các phần tử BSON thấp nhất và cao nhất.
  + Mảng: Kiểu dữ liệu này được sử dụng để lưu giữ các mảng hoặc danh sách hoặc nhiều giá trị vào trong một key.
Timestamp: Giúp thuận tiện cho việc ghi chép hoặc đánh dấu thời điểm một Document được sửa đổi hoặc được thêm vào.
  + Object: Kiểu dữ liệu này được sử dụng cho các Document được nhúng vào.
  + Null: Kiểu dữ liệu này được sử dụng để lưu một giá trị Null.
  + Symbol: Kiểu dữ liệu này được sử dụng giống như một chuỗi, tuy nhiên, nói chung nó được dành riêng cho các ngôn ngữ mà sử dụng kiểu symbol cụ thể.
  + Date : Kiểu dữ liệu này được sử dụng để lưu giữ date và time hiện tại trong định dạng UNIX time. Bạn có thể xác định date time riêng cho bạn bằng việc tạo đối tượng Date và truyền ngày, tháng, năm vào trong đó.
  + Object ID: Kiểu dữ liệu này được sử dụng để lưu giữ ID của Document.
  + Binary data: Kiểu dữ liệu này được sử dụng để lưu giữ dữ liệu nhị phân.
  + Code: Kiểu dữ liệu này được sử dụng để lưu giữ JavaScrip code vào trong Document.
  + Regular expression: Kiểu dữ liệu này được sử dụng để lưu giữ Regular Expresion
  + Chèn document trong mongodb

#### Chèn dữ liệu vào trong Collection
+ Để chèn dữ liệu vào trong Collection trong MongoDB, bạn cần sử dụng phương thức insert() hoặc save().
+ Cú pháp
```
db.COLLECTION_NAME.insert(document)
```

#### Phương thức find() trong MongoDB
+ Để truy vấn dữ liệu từ Collection trong MongoDB, bạn cần sử dụng phương thức find()trong MongoDB.
+ Cú pháp
```
db.COLLECTION_NAME.find()
```
+ Phương thức find() sẽ hiển thị tất cả Document ở dạng không có cấu trúc (hiển thị không theo cấu trúc nào).

#### Phương thức pretty() trong MongoDB
+ Để hiển thị các kết quả theo một cách đã được định dạng, bạn có thể sử dụng phương thức pretty().
+ Cú pháp
```
db.mycol.find().pretty()
```

#### Lệnh findOne()
+ So sánh bằng
```
{<key>:<value>}
db.mycol.find({"by":"tutorials point"}).pretty()
where by = 'tutorials point'
```
+ So sánh nhỏ hơn
```
{<key>:{$lt:<value>}}
db.mycol.find({"likes":{$lt:50}}).pretty()
where likes < 50
```
+ So sánh nhơ hơn hoặc bằng
```
{<key>:{$lte:<value>}}
db.mycol.find({"likes":{$lte:50}}).pretty()
where likes <= 50
```
+ So sánh lơn hơn
```
{<key>:{$gt:<value>}}
db.mycol.find({"likes":{$gt:50}}).pretty()
where likes > 50
```
+ So sánh lớn hơn hoặc bằng
```
{<key>:{$gte:<value>}}
db.mycol.find({"likes":{$gte:50}}).pretty()
where likes >= 50
```
+ So sánh không bằng
```
{<key>:{$ne:<value>}}
db.mycol.find({"likes":{$ne:50}}).pretty()
where likes != 50
```
#### AND trong MongoDB
+ Cú pháp
```
db.mycol.find({key1:value1, key2:value2}).pretty()
```

#### OR trong MongoDB
+ Để truy vấn Document dựa trên điều kiện OR, bạn cần sử dụng từ khóa $or. Cú pháp cơ bản của OR trong MongoDB như sau:
```
db.mycol.find(
   {
      $or: [
	     {key1: value1}, {key2:value2}
      ]
   }
).pretty()
```

#### Phương thức update() trong MongoDB
+ Phương thức update() cập nhật các giá trị trong Document đang tồn tại.
+ Cú pháp cơ bản của phương thức update() là như sau:
```
db.COLLECTION_NAME.update(SELECTIOIN_CRITERIA, UPDATED_DATA)
```

#### Phương thức save() trong MongoDB
+ Phương thức save() thay thế Document đang tồn tại với Document mới đã được truyền trong phương thức save() này.
+ Cú pháp cơ bản của phương thức save() như sau:
```
db.COLLECTION_NAME.save({_id:ObjectId(),NEW_DATA})
```

#### Phương thức remove() trong MongoDB
+ Phương thức remove() trong MongoDB được sử dụng để xóa Document từ Collection. Phương thức remove() nhận hai tham số. Tham số đầu tiên deletion criteria xác định Document để xóa, và tham số thứ hai là justOne.
deletion criteria : (Tùy ý) Xác định Document để xóa.
justOne : (Tùy ý) Nếu được thiết lập là true hoặc 1, thì chỉ xóa một Document.
+ Cú pháp cơ bản của phương thức remove() là như sau:
```
db.COLLECTION_NAME.remove(DELLETION_CRITTERIA)
```

#### Projection trong MongoDB
+ Trong MongoDB, ý nghĩa của projection là chỉ chọn dữ liệu cần thiết thay vì chọn toàn bộ dữ liệu của một Document. Nếu một Document có 5 trường và bạn chỉ cần 3 trường, thì bạn chỉ nên chọn 3 trường từ Document đó.
+ Phương thức find() trong MongoDB, đã được giải thích trong Truy vấn Document, chấp nhận tham số tùy ý thứ hai mà là danh sách các trường bạn muốn lấy. Trong MongoDB, khi bạn thực thi phương thức find(), thì nó hiển thị tất cả các trường của một Document. Để giới hạn điều này, bạn cần thiết lập danh sách các trường với giá trị 1 hoặc 0. Giá trị 1 được sử dụng để hiển thị trường, trong khi 0 được sử dụng để ẩn trường.
+ Cú pháp cơ bản của phương thức find() với projection là như sau:
```
db.COLLECTION_NAME.find({},{KEY:1})
```
+ Bạn nên chú ý trường _id luôn luôn được hiển thị trong khi thực thi phương thức find(), nếu bạn không muốn trường này, thì bạn thiết lập nó là 0.

####Phương thức limit() trong MongoDB
+ Để giới hạn các bản ghi trong MongoDB, bạn cần sử dụng phương thức limit(). Phương thức limit() nhận một tham số ở dạng kiểu số, là số Document mà bạn muốn hiển thị.
+ Cú pháp cơ bản của phương thức limit() là như sau:
```
db.COLLECTION_NAME.find().limit(NUMBER)
```

#### Skip trong mongodb
+ Cú pháp cơ bản của phương thức skip() là như sau:
```
db.COLLECTION_NAME.find().limit(NUMBER).skip(NUMBER)
```
+ Bạn ghi nhớ rằng giá trị mặc định trong phương thức skip() là 0.

#### Sắp xếp bản ghi trong MongoDB
+ Phương thức sort() trong MongoDB
+ Để sắp xếp các Document trong MongoDB, bạn cần sử dụng phương thức sort(). Phương thức sort() nhận một Document chứa danh sách các trường cùng với thứ tự sắp xếp của chúng. Để xác định thứ tự sắp xếp, 1 và -1 được sử dụng. 1 được sử dụng cho thứ tự tăng dần, trong khi -1 được sử dụng cho thứ tự giảm dần.
+ Cú pháp cơ bản của phương thức sort() là như sau:
```
db.COLLECTION_NAME.find().sort({KEY:1})
```
+ Ghi nhớ nếu bạn không xác định thứ tự sắp xếp, thì phương thức sort() sẽ hiển thị Document theo thứ tự tăng dần 

#### Chỉ mục (Index) trong MongoDB 
+ Chỉ mục (Index) hỗ trợ việc phân giải các truy vấn hiệu quả hơn. Nếu không có chỉ mục, MongoDB phải quét qua mọi Document của một Collection để chọn các Document mà kết nối với lệnh truy vấn. Việc quét này có thể không hiệu quả và yêu cầu MongoDB xử lý một số lượng lớn dữ liệu.
+ Chỉ mục (Index) là các cấu trúc dữ liệu đặc biệt, lưu giữ một phần nhỏ của tập hợp dữ liệu, giúp việc “vọc” vào Collection một cách dễ dàng hơn. Chỉ mục lưu giữ giá trị của một trường cụ thể hoặc tập hợp các trường, được sắp xếp bởi giá trị của trường như đã được xác định trong chỉ mục.
+ Phương thức ensureIndex() trong MongoDB
+ Để tạo một chỉ mục, bạn cần sử dụng phương thức ensureIndex() của MongoDB.
+ Cú pháp cơ bản của phương thức ensureIndex() là như sau:
```
db.COLLECTION_NAME.ensureIndex({KEY:1})
```
3.Một số lệnh với robomongo
+ Lệnh điếm số bản ghi trong mongo
```
db.getCollection('webpage').count()
```

#### 4.Link tham khảo
+ Lỗi cài đặt mongo khi 
  + http://askubuntu.com/questions/536875/error-in-installing-mongo-in-virtual-machine


















