### 1.Hướng dẫn cài đặt Docker Engine
#### 1.1.Ubuntu
##### Hướng dẫn cài đặt docker engine
+ https://docs.docker.com/engine/installation/linux/ubuntulinux/
+ Chạy câu lênh sau 
```
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates
$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```
+ Sửa file "/etc/apt/sources.list.d/docker.list"
```
$ sudo gedit /etc/apt/sources.list.d/docker.list
```
+ Thêm vào file "/etc/apt/sources.list.d/docker.list"
  + **Ubuntu Precise 12.04 (LTS)**
  ```
  deb https://apt.dockerproject.org/repo ubuntu-precise main
  ```
  + **Ubuntu Trusty 14.04 (LTS)**
  ```
  deb https://apt.dockerproject.org/repo ubuntu-trusty main
  ```
  + **Ubuntu Wily 15.10**
  ```
  deb https://apt.dockerproject.org/repo ubuntu-wily main
  ```
  + **Ubuntu Xenial 16.04 (LTS)**
  ```
  deb https://apt.dockerproject.org/repo ubuntu-xenial main
  ```
+ Chạy câu lệnh sau 
```
$ sudo apt-get update
$ sudo apt-get purge lxc-docker
$ apt-cache policy docker-engine
```
+ Chạy câu lệnh tiếp theo 
```
$ sudo apt-get update
$ sudo apt-get install docker-engine
$ sudo service docker start
$ sudo docker run hello-world
```
+ Kiểm tra phiên bản docker trên máy 
```
docker --version
```
+ Cập nhật phiên bản docker 
```
$ sudo apt-get upgrade docker-engine
```
+ Gỡ bỏ docker trên máy 
```
$ sudo apt-get purge docker-engine
$ sudo apt-get autoremove --purge docker-engine
$ rm -rf /var/lib/docker
```
##### Hướng dẫn cài đặt docker compose
+ Thực hiện các câu lệnh sau 
```
$ sudo curl -L https://github.com/docker/compose/releases/download/1.6.2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
$ docker-compose --version
or 
$ docker version
```

### 2.Docker
#### Tạo ứng dựng hello với docker
+ Chạy ứng dụng hello world
```
$ docker run hello-world
```
#### Một số lệnh với docker
+ Hiển thị toàn bộ các container đang chạy 
```
$ docker ps -a
or
$ docker ps 
```
+ Xóa một container đang chạy 
```
$ docker rm -f CONTAINER_ID 
```
+ Hiển thị các images  
```
docker images 
```
+ Push một images từ trên docker hub về máy 
```
$ docker push NAME_IMAGE:TAG
```
+ Di chuyển vào máy ảo docker 
```
$ docker run -t -i ubuntu /bin/bash
```
   + **docker run** chạy một container
   + **-t** truy cập vào teminal 
   + **-i** image 
   + **ubuntu** chạy image ubuntu
   + **/bin/bash** truy cập vào teminal của máy ảo
+ Kiểm tra IP của một container 
```
$ docker inspect IMAGE_ID | grep IPA
```

### 3.Hướng dẫn build một image 
+ Tạo một thư mục "mydockerbuild"
```
$ mkdir mydockerbuild
$ cd mydockerbuild
```
+ Tạo tạo file "Dockerfile"
```
$ touch Dockerfile
```
+ Thêm nội dung vào file "Dockerfile"
```
FROM docker/whalesay:latest
```
  + **FROM** nền tảng để build một image

+ Thêm nội dung vào file "Dockerfile"
```
RUN apt-get -y update && apt-get install -y fortunes
CMD /usr/games/fortune -a | cowsay
```
  + **RUN** chạy các câu lệnh 

+ Lưu file "Dockerfile" lại
+ Build image
```
docker build -t docker-whale .
```

### 4.Docker image
#### 4.1.Nội dung của một Dockerfile
+ **FROM** nền tảng build image
+ **RUN** Thực thi các câu lệnh
+ **CMD ["mongod"]** chạy ứng dụng của bạn 
+ **EXPOSE** mở port khi chạy một image
+ **ENV** thêm biến môi trường
+ **ADD** và **COPY** copy file từ máy thật vào máy ảo 
+ **VOLUME** copy data từ máy ảo ra máy thật khi nào chạy thì loat data từ máy thật 

## Hướng dẫn tạo một web với docker
+ https://www.linkedin.com/pulse/serve-static-files-from-docker-via-nginx-basic-example-arun-kumar/








