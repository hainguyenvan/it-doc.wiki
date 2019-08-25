### 1.Kiến trúc của docker
#### Tìm hiểu docker
+ Docker là một nền tảng mã nguồn mở giúp cho các developing triển khai được ứng dụng của mình mà không cần quan tâm đến phần cứng
+ Docker chạy trực tiếp trên nhân của máy tính vật lý,giúp quản lý và deploy ứng dụng
+ Docker chạy các ứng dụng một cách độc lập,thống nhất

#### Các thành phần chính của docker
+ Docker có 2 thành phần chính là : 
  + Docker egine :là thành chính để đóng gói các ứng dụng
  + Docker hub :là dịch vụ cloud để chia sẻ ứng dụng và tự động hóa chuỗi các công việc liên tục, có thể thao tác pull/push với các images

#### Kiến trúc của docker
+ Docker sử dụng một kiến trúc client-server.Docker client và Docker daemon có thể chạy trên cùng một hệ thống, hoặc cũng có thể kết nối một client Docker một daemon Docker từ xa. Các client Docker và daemon giao tiếp thông qua sockets hoặc thông qua một API RESTful
![](https://docs.docker.com/engine/article-img/architecture.svg)
+ Docker daemon
+ Docker client
+ Docker images :là một "read-only template"
+ Docker registries : Là kho chứa images. Người dùng có thể tạo ra các images của mình và tải lên đây hoặc tải về các images được chia sẻ
+ Docker container : hoạt động giống như một thư mục (directory), chứa tất cả những thứ cần thiết để một ứng dụng có thể chạy được. Mỗi một docker container được tạo ra từ một docker image. Các thao tác với một container : chạy, bật, dừng, di chuyển, và xóa
+ Dockerfile : là một file chứa tập hợp các lệnh để Docker có thể đọc và thực hiện để đóng gói một image theo yêu cầu người dùng
+ Orchestration : là các công cụ, dịch vụ dùng để điều phối và quản lý nhiều containers sao cho chúng làm việc hiệu quả nhất

### 2.Hướng dẫn cài đặt docker(Ubuntu 16.04)
#### 2.1.Cài đặt Docker
+ Tham khảo :https://docs.docker.com/engine/installation/linux/ubuntulinux/
+ Cập nhật các package
```
sudo apt-get update
```
+ Cài đặt docker
```
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
apt-cache policy docker-engine
sudo apt-get install -y docker-engine
```
+ Kiểm tra docker trên máy
```
docker --version
```
#### 2.2.Cài đặt Docker-Compose 
+ Chạy câu lênh sau 
```
curl -L https://github.com/docker/compose/releases/download/1.6.2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
+ Kiểm tra version docker-compose trên máy 
```
$ docker-compose --version
```

### 3.Một số lệnh trên docker
+ Hiển thị những images trên máy
```
docker images
```
+ Liệt kê những container đang chạy 
```
docker ps
```
+ Lệnh liệt kê tất cả các container đang chạy và các container chạy ẩn
```
docker ps -a
```
+ Lệnh tải một image về máy
```
docker pull NAME:TAG
```
+ Tạo một container và chạy nó 
```
docker run NAME:TAG
```
+ Truy cập vào terminal của máy ảo docker
```
docker exec -i -t CONTAINER_ID /bin/bash
```
+ Container đã stop rồi vẫn có thể chạy lại được
```
docker start -a {container_id}
```
+ Xóa 1 container
```
docker rm {container_id}
```
+ Xóa tất cả các container đã dừng
```
docker rm `docker ps --no-trunc -aq`
```
+ Xóa một container đang chạy
```
docker rm -f {container_id} 
```
+ Xóa một image 
```
docker rmi {image_id}
or
docker rmi -f {image_id}
```
+ Xem ip của image
```
docker inspect <container id> | grep IPA
```

### 4.Hướng dẫn sử dụng docker


### 5.Build một docker-compose
+ Các thành phần của một docker-compose
  + docker-compose.yml
    + app-1/
       + app/
       + file-1
       + file-2
       + Dockerfile
       + run.sh
+ Xét hostname
```
hostname: mongo.io 
```
+ Volumes data
```
volumes:                                            
       - ./data/mongo:/data/db
```
+ File "docker-compose.yml"
```
version: "2"

services:
  mongo.io:
    build: ./mongo-2.6/.
    hostname: mongo.io 
    volumes:                                            
       - ./data/mongo:/data/db
  nutch:
    build: ./nutch-2.3/.
    command: 'bash run.sh'
```
+ Build một docker-compose
```
docker-compose build
```
+ Xóa cache 
```
docker-compose build --no-cache
```
+ Run docker-compose
```
docker-compose up
```
* Rebuild docker container
```
# docker-compose up --force-recreate --build
```

### 6.Tham khảo
+ http://blog.appconus.com/2016/04/17/docker-cho-nguoi-moi-bat-dau-p2/
+ https://docs.docker.com/engine/reference/builder/
+ http://labs.septeni-technology.jp/technote/gioi-thieu-docker/
+ https://docs.docker.com/engine/installation/linux/ubuntulinux/


