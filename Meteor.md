### 1.Cài đặt meteor
+ Chạy câu lệnh sau 
```
curl https://install.meteor.com/ | sh
```
+ Download mongoclient
```
https://github.com/rsercano/mongoclient/archive/master.zip
```
+ Giải nén
```
unzip file.zip
```
+ Cấu hình trong "environment"
```
export ROOT_URL=http://localhost:3000/mongoclient
export MONGOCLIENT_AUTH=true
export MONGOCLIENT_USERNAME=sercan
export MONGOCLIENT_PASSWORD=123456
```
+ Chạy câu lệnh sau
```
cd MONGOCLIENT_ROOT
meteor --port 3000
```

### 2.Tham khảo
+ https://github.com/rsercano/mongoclient
+ https://github.com/rsercano/mongoclient/wiki

