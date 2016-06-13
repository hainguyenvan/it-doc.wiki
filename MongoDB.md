# MONGODB 

## 1.Hướng dẫn cài đặt mongo(Ubuntu 15.04) 
+ Cài đặt mongoDB
+ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
+ echo "deb http://repo.mongodb.org/apt/debian wheezy/mongodb-org/3.0 main" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
+ sudo apt-get update
+ sudo apt-get install -y mongodb-org
=> Test install mongo : mongod --version

2.Tìm hiểu về mongodb
2.1.Data modeling
- Dữ liệu trong MongoDB có một Schema linh động. Các Document trong cùng Collection không cần thiết phải có cùng tập hợp các trường hoặc cấu trúc, và các trường chung trong các Document của Collection có thể giữ các kiểu dữ liệu khác nhau
- Collection trong mongo như như là table trong cớ sở dữ liệu có quan hệ - Một số chú ý trong khi thiết kế Schema trong MongoDB
Thiết kế Schema của bạn theo yêu cầu của người dùng.
Tổ hợp các đối tượng vào trong một Document nếu bạn sẽ sử dụng các đối tượng đó cùng nhau. Nếu không, bạn nên phân biệt chúng (nhưng đảm bảo là không cần thiết sử dụng các Join).
Sao dữ liệu (nhưng có giới hạn) bởi vì không gian trên đĩa không là gì khi so sánh với thời gian tính toán.
Thực hiện Join trong khi ghi, đừng thực hiện trong khi đọc.
Tối ưu hóa Schema của bạn với các trường hợp thường xuyên sử dụng.
Thực hiện Aggregation phức tạp trong Schema đó.
2.2.Một số lệnh  thao tác trên mongo
Lệnh start mongo
sudo service mongod start
Lênh lệnh kiểm tra trạng thái mongo
service mongod status
Lệnh mongo shell
mongo
Lệnh kiểm tra trạng thái mongo đang làm việc
Db


Lệnh use trong MongoDB
Lệnh use DATABASE_NAME trong MongoDB được sử dụng để tạo cơ sở dữ liệu. Lệnh này sẽ tạo một cơ sở dữ liệu mới, nếu nó chưa tồn tài, nếu không thì, lệnh này sẽ trả về cơ sở dữ liệu đang tồn tại.
Cú pháp
Cú pháp cơ bản của lệnh use DATABASE_NAME là như sau:
use DATABASE_NAME
Ví dụ
Nếu bạn muốn tạo một cơ sở dữ liệu có tên là mydb, bạn sử dụng lệnh use DATABASE như sau:
>use mydb
switched to db mydb
Để kiểm tra cơ sở dữ liệu đã chọn hiện tại, bạn sử dụng lệnh db.
>db
mydb
Nếu bạn muốn kiểm tra danh sách các cơ sở dữ liệu, bạn sử dụng lệnh show dbs.
>show dbs
local     0.78125GB
test      0.23012GB
Cơ sở dữ liệu mydb đã được tạo của bạn không có trong danh sách này. Để hiển thị nó, bạn cần chèn ít nhất một Collection vào trong đó.
>db.movie.insert({"name":"tutorials point"})
>show dbs
local      0.78125GB
mydb       0.23012GB
test       0.23012GB
Trong MongoDB, cơ sở dữ liệu mặc định là test. Nếu bạn đã không tạo bất kỳ cơ sở dữ liệu nào, thì các Collection sẽ được lưu giữ trong test.
Phương thức dropDatabase() trong MongoDB
Lệnh db.dropDatabase() trong MongoDB được sử dụng để xóa một cơ sở dữ liệu đang tồn tại.
Cú pháp
Cú pháp cơ bản của lệnh dropDatabase() là như sau:
db.dropDatabase()
Lệnh này sẽ xóa cơ sở dữ liệu đã chọn. Nếu bạn không chọn bất kỳ cơ sở dữ liệu nào, thì nó sẽ xóa cơ sở dữ liệu mặc định test.
Ví dụ
Đầu tiên, bạn kiểm tra danh sách các cơ sở dữ liệu có sẵn bởi sử dụng lệnh show dbs.
>show dbs
local      0.78125GB
mydb       0.23012GB
test       0.23012GB
Nếu bạn muốn xóa cơ sở dữ liệu mới mydb, thì lệnh dropDatabase() sẽ là như sau:
>use mydb
switched to db mydb
>db.dropDatabase()
>{ "dropped" : "mydb", "ok" : 1 }
Bây giờ, thử kiểm tra danh sách các cơ sở dữ liệu.
>show dbs
local      0.78125GB
test       0.23012GB

Phương thức createCollection() trong MongoDB
Phương thức db.createCollection(name, options) trong MongoDB được sử dụng để tạo Collection.
Cú pháp
Cú pháp cơ bản của lệnh createCollection() trong MongoDB như sau:
db.createCollection(name, options)
Trong lệnh trên, name là tên của Collection. Options là một Document và được sử dụng để xác định cấu hình cho Collection.
Tham số
Kiểu
Miêu tả
Name
Chuỗi
Tên của Collection
Options
Document
(Tùy ý) Xác định các tùy chọn về kích cỡ bộ nhớ và việc lập chỉ mục
Tham số options là tùy ý, vì thế bạn chỉ cần xác định tên của Collection. Dưới đây là danh sách các tùy chọn bạn có thể sử dụng:
Trường
Kiểu
Miêu tả
capped
Boolean
(Tùy ý) Nếu true, kích hoạt một Capped Collection. Đây là một Collection có kích cỡ cố định mà tự động ghi đè các entry cũ nhất khi nó tiếp cận kích cỡ tối đa. Nếu bạn xác định là true, thì bạn cũng cần xác định tham số size
autoIndexID
Boolean
(Tùy ý) Nếu true, tự động tạo chỉ mục trên các trường _id. Giá trị mặc định là false
size
Số
(Tùy ý) Xác định kích cỡ tối đa (giá trị byte) cho một Capped Collection. Nếu tham số capped là true, thì bạn cũng cần xác định trường này
max
Số
(Tùy ý) Xác định số Document tối đa được cho phép trong một Capped Colleciton
Trong khi thực hiện việc chèn dữ liệu vào Document, đầu tiên MongoDB kiểm tra trường size của Capped Collection, sau đó nó kiểm tra trường max.
Ví dụ
Cú pháp cơ bản của phương thức createCollection() mà không có các options là như sau:
>use test
switched to db test
>db.createCollection("mycollection")
{ "ok" : 1 }
>
Bạn có thể kiểm tra Collection đã tạo bởi sử dụng lệnh show collections như sau:
>show collections
mycollection
system.indexes
Các ví dụ sau minh họa cú pháp của phương thức createCollection() với một số options quan trọng.
>db.createCollection("mycol", { capped : true, autoIndexID : true, size : 6142800, max : 10000 } )
{ "ok" : 1 }

Trong MongoDB, bạn không cần tạo Collection. MongoDB tạo Collection một cách tự động, khi bạn chèn một số Document.
>db.tutorialspoint.insert({"name" : "tutorialspoint"})
>show collections
mycol
mycollection
system.indexes
tutorialspoint


Xóa collection
Phương thức drop() trong MongoDB
Phương thức db.collection.drop() trong MongoDB được sử dụng để xóa một Collection từ cơ sở dữ liệu.
Cú pháp
Cú pháp cơ bản của lệnh drop() là như sau:
db.COLLECTION_NAME.drop()
Ví dụ
Đầu tiên, bạn kiểm tra các Collection có sẵn bên trong cơ sở dữ liệu mydb.
>use mydb
switched to db mydb
>show collections
mycol
mycollection
system.indexes
tutorialspoint
>
Bây giờ, bạn xóa Collection với tên mycollection như sau:
>db.mycollection.drop()
true
>
Sau đó, kiểm tra lần nữa các Collection bên trong cơ sở dữ liệu:
>show collections
mycol
system.indexes
tutorialspoint
>
Phương thức drop() sẽ trả về true, nếu Collection đã chọn bị xóa thành công, nếu không, nó sẽ trả về false.

Kieu du lieu trong mongodb
MongoDB hỗ trợ nhiều kiểu dữ liệu được liệt kê dưới đây:
Chuỗi: Đây là kiểu dữ liệu được sử dụng phổ biến nhất để lưu giữ dữ liệu. Chuỗi trong MongoDB phải là UTF-8 hợp lệ.
Số nguyên: Kiểu dữ liệu này được sử dụng để lưu một giá trị số. Số nguyên có thể là 32 bit hoặc 64 bit phụ thuộc vào Server của bạn.
Boolean: Kiểu dữ liệu này được sử dụng để lưu giữ một giá trị Boolean (true/false).
Double: Kiểu dữ liệu này được sử dụng để lưu các giá trị số thực dấu chấm động.
Min/ Max keys: Kiểu dữ liệu này được sử dụng để so sánh một giá trị với các phần tử BSON thấp nhất và cao nhất.
Mảng: Kiểu dữ liệu này được sử dụng để lưu giữ các mảng hoặc danh sách hoặc nhiều giá trị vào trong một key.
Timestamp: Giúp thuận tiện cho việc ghi chép hoặc đánh dấu thời điểm một Document được sửa đổi hoặc được thêm vào.
Object: Kiểu dữ liệu này được sử dụng cho các Document được nhúng vào.
Null: Kiểu dữ liệu này được sử dụng để lưu một giá trị Null.
Symbol: Kiểu dữ liệu này được sử dụng giống như một chuỗi, tuy nhiên, nói chung nó được dành riêng cho các ngôn ngữ mà sử dụng kiểu symbol cụ thể.
Date : Kiểu dữ liệu này được sử dụng để lưu giữ date và time hiện tại trong định dạng UNIX time. Bạn có thể xác định date time riêng cho bạn bằng việc tạo đối tượng Date và truyền ngày, tháng, năm vào trong đó.
Object ID: Kiểu dữ liệu này được sử dụng để lưu giữ ID của Document.
Binary data: Kiểu dữ liệu này được sử dụng để lưu giữ dữ liệu nhị phân.
Code: Kiểu dữ liệu này được sử dụng để lưu giữ JavaScrip code vào trong Document.
Regular expression: Kiểu dữ liệu này được sử dụng để lưu giữ Regular Expresion
Chèn document trong mongodb
Để chèn dữ liệu vào trong Collection trong MongoDB, bạn cần sử dụng phương thứcinsert() hoặc save().
Cú pháp
Cú pháp cơ bản của lệnh insert() như sau:
>db.COLLECTION_NAME.insert(document)
Ví dụ
>db.mycol.insert({
   _id: ObjectId(7df78ad8902c),
   title: 'MongoDB Overview', 
   description: 'MongoDB is no sql database',
   by: 'tutorials point',
   url: 'http://www.tutorialspoint.com',
   tags: ['mongodb', 'database', 'NoSQL'],
   likes: 100
})
Ở đây, mycol là tên của Collection, đã được tạo trong chương trước. Nếu Collection này chưa tồn tại trong cơ sở dữ liệu, thì MongoDB sẽ tạo Collection này và sau đó chèn Document vào trong nó.
Trong Document được chèn, nếu chúng ta không xác định tham số _id, thì MongoDB gán một ObjectId duy nhất cho Document này.
_id là một số thập lục phân duy nhất, dài 12 byte cho mỗi Document trong một Collection. 12 byte được phân chia như sau (đã được mô tả trong các chương trước):
_id: ObjectId(4 bytes timestamp, 3 bytes machine id, 2 bytes process id, 3 bytes incrementer)
Để chèn nhiều Document trong một truy vấn đơn, bạn có thể truyền một mảng các Document trong lệnh insert().
Ví dụ
>db.post.insert([
{
   title: 'MongoDB Overview', 
   description: 'MongoDB is no sql database',
   by: 'tutorials point',
   url: 'http://www.tutorialspoint.com',
   tags: ['mongodb', 'database', 'NoSQL'],
   likes: 100
},
{
   title: 'NoSQL Database', 
   description: 'NoSQL database doesn't have tables',
   by: 'tutorials point',
   url: 'http://www.tutorialspoint.com',
   tags: ['mongodb', 'database', 'NoSQL'],
   likes: 20, 
   comments: [	
      {
         user:'user1',
         message: 'My first comment',
         dateCreated: new Date(2013,11,10,2,35),
         like: 0 
      }
   ]
}
])
Để chèn dữ liệu vào trong Document, bạn cũng có thể sử dụng db.post.save(document). Nếu bạn không xác định _id trong Document, thì phương thức save() sẽ làm việc giống như phương thức insert(). Nếu bạn xác định _id, thì nó sẽ thay thế toàn bộ dữ liệu của Document chứa _id khi được xác định trong phương thức save().
Truy vấn dữ liệu trong mongodb
Phương thức find() trong MongoDB
Để truy vấn dữ liệu từ Collection trong MongoDB, bạn cần sử dụng phương thức find()trong MongoDB.
Cú pháp
Cú pháp cơ bản của phương thức find() là như sau:
>db.COLLECTION_NAME.find()
Phương thức find() sẽ hiển thị tất cả Document ở dạng không có cấu trúc (hiển thị không theo cấu trúc nào).
Phương thức pretty() trong MongoDB
Để hiển thị các kết quả theo một cách đã được định dạng, bạn có thể sử dụng phương thứcpretty().
Cú pháp
>db.mycol.find().pretty()
Ví dụ
>db.mycol.find().pretty()
{
   "_id": ObjectId(7df78ad8902c),
   "title": "MongoDB Overview", 
   "description": "MongoDB is no sql database",
   "by": "tutorials point",
   "url": "http://www.tutorialspoint.com",
   "tags": ["mongodb", "database", "NoSQL"],
   "likes": "100"
}
>
Ngoài phương thức find(), trong MongoDB còn có phương thức findOne() sẽ chỉ trả về một Document.
Truy vấn trong MongoDB mà tương đương mệnh đề WHERE trong RDBMS
Để truy vấn Document dựa trên một số điều kiện nào đó, bạn có thể sử dụng các phép toán sau:
Phép toán
Cú pháp
Ví dụ
Mệnh đề WHERE tương đương
Equality
{<key>:<value>}
db.mycol.find({"by":"tutorials point"}).pretty()
where by = 'tutorials point'
Less Than
{<key>:{$lt:<value>}}
db.mycol.find({"likes":{$lt:50}}).pretty()
where likes < 50
Less Than Equals
{<key>:{$lte:<value>}}
db.mycol.find({"likes":{$lte:50}}).pretty()
where likes <= 50
Greater Than
{<key>:{$gt:<value>}}
db.mycol.find({"likes":{$gt:50}}).pretty()
where likes > 50
Greater Than Equals
{<key>:{$gte:<value>}}
db.mycol.find({"likes":{$gte:50}}).pretty()
where likes >= 50
Not Equals
{<key>:{$ne:<value>}}
db.mycol.find({"likes":{$ne:50}}).pretty()
where likes != 50
AND trong MongoDB
Cú pháp
Trong phương thức find(), nếu bạn truyền nhiều key bằng cách phân biệt chúng bởi dấu phảy (,), thì MongoDB xem nó như là điều kiện AND. Cú pháp cơ bản của AND trong MongoDB như sau:
>db.mycol.find({key1:value1, key2:value2}).pretty()
Ví dụ
Ví dụ sau hiển thị tất cả loạt bài hướng dẫn (tutorials) được viết bởi 'tutorials point' có title là 'MongoDB Overview'
>db.mycol.find({"by":"tutorials point","title": "MongoDB Overview"}).pretty()
{
   "_id": ObjectId(7df78ad8902c),
   "title": "MongoDB Overview", 
   "description": "MongoDB is no sql database",
   "by": "tutorials point",
   "url": "http://www.tutorialspoint.com",
   "tags": ["mongodb", "database", "NoSQL"],
   "likes": "100"
}
>
Mệnh đề WHERE tương đương với ví dụ trên sẽ là ' where by='tutorials point' AND title='MongoDB Overview' '. Bạn có thể truyền bất kỳ số cặp key-value nào trong mệnh đề find.
OR trong MongoDB
Cú pháp
Để truy vấn Document dựa trên điều kiện OR, bạn cần sử dụng từ khóa $or. Cú pháp cơ bản của OR trong MongoDB như sau:
>db.mycol.find(
   {
      $or: [
	     {key1: value1}, {key2:value2}
      ]
   }
).pretty()
Ví dụ
Ví dụ sau sẽ hiển thị tất cả loạt bài hướng dẫn (tutorials) được viết bởi 'tutorials point' hoặc có title là 'MongoDB Overview'
>db.mycol.find({$or:[{"by":"tutorials point"},{"title": "MongoDB Overview"}]}).pretty()
{
   "_id": ObjectId(7df78ad8902c),
   "title": "MongoDB Overview", 
   "description": "MongoDB is no sql database",
   "by": "tutorials point",
   "url": "http://www.tutorialspoint.com",
   "tags": ["mongodb", "database", "NoSQL"],
   "likes": "100"
}
>
Sử dụng AND và OR cùng nhau trong MongoDB
Ví dụ
Ví dụ sau hiển thị các Document mà có các like lớn hơn 100 và có title là hoặc 'MongoDB Overview' hoặc bởi là 'tutorials point'. Mệnh đề WHERE trong truy vấn SQL tương đương là'where likes>10 AND (by = 'tutorials point' OR title = 'MongoDB Overview')'
>db.mycol.find({"likes": {$gt:10}, $or: [{"by": "tutorials point"},{"title": "MongoDB Overview"}]}).pretty()
{
   "_id": ObjectId(7df78ad8902c),
   "title": "MongoDB Overview", 
   "description": "MongoDB is no sql database",
   "by": "tutorials point",
   "url": "http://www.tutorialspoint.com",
   "tags": ["mongodb", "database", "NoSQL"],
   "likes": "100"
}
>


Cập nhật Document 
Phương thức update() hoặc save() trong MongoDB được sử dụng để cập nhật Document vào trong một Collection. Phương thức update() cập nhật các giá trị trong Document đang tồn tại trong khi phương thức save() thay thế Document đang tồn tại với Document đã truyền trong phương thức save() đó.
Phương thức update() trong MongoDB
Phương thức update() cập nhật các giá trị trong Document đang tồn tại.
Cú pháp
Cú pháp cơ bản của phương thức update() là như sau:
>db.COLLECTION_NAME.update(SELECTIOIN_CRITERIA, UPDATED_DATA)
Ví dụ
Bạn theo dõi Collection có tên mycol có dữ liệu sau:
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"MongoDB Overview"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
Ví dụ sau sẽ thiết lập tiêu đề mới 'New MongoDB Tutorial' của Document có tiêu đề là 'MongoDB Overview':
>db.mycol.update({'title':'MongoDB Overview'},{$set:{'title':'New MongoDB Tutorial'}})
>db.mycol.find()
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"New MongoDB Tutorial"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
>
Theo mặc định, MongoDB sẽ chỉ cập nhật một Document đơn, để cập nhật nhiều Document, bạn thiết lập tham số 'multi' thành true.
>db.mycol.update({'title':'MongoDB Overview'},{$set:{'title':'New MongoDB Tutorial'}},{multi:true})
Phương thức save() trong MongoDB
Phương thức save() thay thế Document đang tồn tại với Document mới đã được truyền trong phương thức save() này.
Cú pháp
Cú pháp cơ bản của phương thức save() như sau:
>db.COLLECTION_NAME.save({_id:ObjectId(),NEW_DATA})
Ví dụ
Ví dụ sau sẽ thay thế Document với _id là '5983548781331adf45ec7'.
>db.mycol.save(
   {
      "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point New Topic", "by":"Tutorials Point"
   }
)
>db.mycol.find()
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"Tutorials Point New Topic", "by":"Tutorials Point"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
>

Xóa Document trong mongo
Phương thức remove() trong MongoDB
Phương thức remove() trong MongoDB được sử dụng để xóa Document từ Collection. Phương thức remove() nhận hai tham số. Tham số đầu tiên deletion criteria xác định Document để xóa, và tham số thứ hai là justOne.
deletion criteria : (Tùy ý) Xác định Document để xóa.
justOne : (Tùy ý) Nếu được thiết lập là true hoặc 1, thì chỉ xóa một Document.
Cú pháp
Cú pháp cơ bản của phương thức remove() là như sau:
>db.COLLECTION_NAME.remove(DELLETION_CRITTERIA)
Ví dụ
Bạn theo dõi Collection có tên mycol có dữ liệu sau:
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"MongoDB Overview"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
Ví dụ sau sẽ xóa tất cả Document có title là 'MongoDB Overview':
>db.mycol.remove({'title':'MongoDB Overview'})
>db.mycol.find()
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
>
Chỉ xóa một Document trong MongoDB
Nếu có nhiều bản ghi và bạn chỉ muốn xóa bản ghi đầu tiên, thì thiết lập tham số justOnetrong phương thức remove().
>db.COLLECTION_NAME.remove(DELETION_CRITERIA,1)
Xóa tất cả Document trong MongoDB
Nếu bạn không xác định deletion criteria, thì MongoDB sẽ xóa toàn bộ Document từ Collection. Điều này tương đương với lệnh truncate trong SQL.
>db.mycol.remove()
>db.mycol.find()
>
Projection trong MongoDB
Trong MongoDB, ý nghĩa của projection là chỉ chọn dữ liệu cần thiết thay vì chọn toàn bộ dữ liệu của một Document. Nếu một Document có 5 trường và bạn chỉ cần 3 trường, thì bạn chỉ nên chọn 3 trường từ Document đó.
Phương thức find() trong MongoDB
Phương thức find() trong MongoDB, đã được giải thích trong Truy vấn Document, chấp nhận tham số tùy ý thứ hai mà là danh sách các trường bạn muốn lấy. Trong MongoDB, khi bạn thực thi phương thức find(), thì nó hiển thị tất cả các trường của một Document. Để giới hạn điều này, bạn cần thiết lập danh sách các trường với giá trị 1 hoặc 0. Giá trị 1 được sử dụng để hiển thị trường, trong khi 0 được sử dụng để ẩn trường.
Cú pháp
Cú pháp cơ bản của phương thức find() với projection là như sau:
>db.COLLECTION_NAME.find({},{KEY:1})
Ví dụ
Bạn theo dõi Collection với tên mycol có dữ liệu sau:
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"MongoDB Overview"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
Ví dụ sau sẽ hiển thị tiêu đề của Document trong khi truy vấn nó.
>db.mycol.find({},{"title":1,_id:0})
{"title":"MongoDB Overview"}
{"title":"NoSQL Overview"}
{"title":"Tutorials Point Overview"}
>
Bạn nên chú ý trường _id luôn luôn được hiển thị trong khi thực thi phương thức find(), nếu bạn không muốn trường này, thì bạn thiết lập nó là 0.
Giới hạn bản ghi trong MongoDB
Phương thức limit() trong MongoDB
Để giới hạn các bản ghi trong MongoDB, bạn cần sử dụng phương thức limit(). Phương thức limit() nhận một tham số ở dạng kiểu số, là số Document mà bạn muốn hiển thị.
Cú pháp
Cú pháp cơ bản của phương thức limit() là như sau:
>db.COLLECTION_NAME.find().limit(NUMBER)
Ví dụ
Bạn theo dõi Collection với tên mycol có dữ liệu sau:
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"MongoDB Overview"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
Ví dụ sau chỉ hiển thị 2 Document trong khi truy vấn.
>db.mycol.find({},{"title":1,_id:0}).limit(2)
{"title":"MongoDB Overview"}
{"title":"NoSQL Overview"}
>
Nếu bạn không xác định tham số trong phương thức limit(), thì nó sẽ hiển thị tất cả Document từ Collection đó.
Phương thức skip() trong MongoDB
Ngoài phương thức limit(), trong MongoDB có một phương thức khác là skip() cũng nhận một tham số ở dạng số và được sử dụng để nhảy qua số Document đã xác định.
Cú pháp
Cú pháp cơ bản của phương thức skip() là như sau:
>db.COLLECTION_NAME.find().limit(NUMBER).skip(NUMBER)
Ví dụ
Ví dụ sau sẽ chỉ hiển thị Document thứ hai.
>db.mycol.find({},{"title":1,_id:0}).limit(1).skip(1)
{"title":"NoSQL Overview"}
>
Bạn ghi nhớ rằng giá trị mặc định trong phương thức skip() là 0.

Sắp xếp bản ghi trong MongoDB
Phương thức sort() trong MongoDB
Để sắp xếp các Document trong MongoDB, bạn cần sử dụng phương thức sort(). Phương thức sort() nhận một Document chứa danh sách các trường cùng với thứ tự sắp xếp của chúng. Để xác định thứ tự sắp xếp, 1 và -1 được sử dụng. 1 được sử dụng cho thứ tự tăng dần, trong khi -1 được sử dụng cho thứ tự giảm dần.
Cú pháp
Cú pháp cơ bản của phương thức sort() là như sau:
>db.COLLECTION_NAME.find().sort({KEY:1})
Ví dụ
Bạn theo dõi Collection với tên mycol có dữ liệu sau:
{ "_id" : ObjectId(5983548781331adf45ec5), "title":"MongoDB Overview"}
{ "_id" : ObjectId(5983548781331adf45ec6), "title":"NoSQL Overview"}
{ "_id" : ObjectId(5983548781331adf45ec7), "title":"Tutorials Point Overview"}
Ví dụ sau hiển thị Document được sắp xếp bởi title theo thứ tự giảm dần.
>db.mycol.find({},{"title":1,_id:0}).sort({"title":-1})
{"title":"Tutorials Point Overview"}
{"title":"NoSQL Overview"}
{"title":"MongoDB Overview"}
>
Ghi nhớ nếu bạn không xác định thứ tự sắp xếp, thì phương thức sort() sẽ hiển thị Document theo thứ tự tăng dần
Chỉ mục (Index) trong MongoDB
Chỉ mục (Index) hỗ trợ việc phân giải các truy vấn hiệu quả hơn. Nếu không có chỉ mục, MongoDB phải quét qua mọi Document của một Collection để chọn các Document mà kết nối với lệnh truy vấn. Việc quét này có thể không hiệu quả và yêu cầu MongoDB xử lý một số lượng lớn dữ liệu.
Chỉ mục (Index) là các cấu trúc dữ liệu đặc biệt, lưu giữ một phần nhỏ của tập hợp dữ liệu, giúp việc “vọc” vào Collection một cách dễ dàng hơn. Chỉ mục lưu giữ giá trị của một trường cụ thể hoặc tập hợp các trường, được sắp xếp bởi giá trị của trường như đã được xác định trong chỉ mục.
Phương thức ensureIndex() trong MongoDB
Để tạo một chỉ mục, bạn cần sử dụng phương thức ensureIndex() của MongoDB.
Cú pháp
Cú pháp cơ bản của phương thức ensureIndex() là như sau:
>db.COLLECTION_NAME.ensureIndex({KEY:1})
Ở đây, key là tên của trường mà bạn muốn tạo chỉ mục và 1 là cho thứ tự tăng dần. Để tạo chỉ mục theo thứ tự giảm dần, bạn cần sử dụng -1.
Ví dụ
>db.mycol.ensureIndex({"title":1})
>
Trong phương thức ensureIndex(), bạn có thể truyền nhiều trường, để tạo chỉ mục trên nhiều trường, bạn sử dụng:
>db.mycol.ensureIndex({"title":1,"description":-1})
>
Phương thức ensureIndex() cũng chấp nhận danh sách các tùy chọn tùy ý, được liệt kê dưới đây:
Tham số
Kiểu
Miêu tả
background
Boolean
Xây dựng chỉ mục trong Background để mà nó không gây trở ngại các hoạt động cơ sở dữ liệu khác. Xác định true để xây dựng trong Background. Giá trị mặc định là false
unique
Boolean
Tạo một unique index để mà Collection đó sẽ không chấp nhận việc chèn các Document có key kết nối với một giá trị đang tồn tại trong chỉ mục. Xác định là true để tạo unique index. Giá trị mặc định là false
name
Chuỗi
Tên của chỉ mục. Nếu không được xác định, MongoDB tạo một tên chỉ mục bằng cách nối chuỗi các tên của các trường đã được lập chỉ mục và sắp xếp thứ tự
dropDups
Boolean
Tạo một dropDups index trên một trường mà có thể có các bản sao. MongoDB chỉ lập chỉ mục choc ho lần xuất hiện đầu tiên của key và xóa tất cả Document từ Collection mà chứa lần xuất hiện tiếp theo của key đó. Xác định true để tạo dropDups index. Giá trị mặc định là false
sparse
Boolean
Nếu true, chỉ mục chỉ tham chiếu tới các Document với trường đã xác định. Các chỉ mục này sử dụng ít không gian hơn, nhưng vận hành theo cách khác nhau trong một số tình huống (cụ thể với sắp xếp). Giá trị mặc định là false
expireAfterSeconds
Số nguyên
Xác định một giá trị (bằng giây), dưới dạng một TTL để điều khiển thời gian bao lâu MongoDB duy trì các Document trong Collection này
v
Phiên bản index
Số phiên bản của chỉ mục. Phiên bản mặc định phụ thuộc vào phiên bản của MongoDB đang chạy khi tạo chỉ mục
weights
document
Là một số trong dãy từ 1 tới 99999 và biểu thị ý nghĩa của trường quan hệ tới các trường được lập chỉ mục khác về mặt score
default_language
Chuỗi
Với một text index, đây là ngôn ngữ xác định các qui tắc của chỉ mục. Giá trị mặc định là english
language_override
Chuỗi
Với một text index, xác định tên của trường được chứa trong Document, ngôn ngữ để nạp chồng ngôn ngữ mặc định. Giá trị mặc định là language















