## Docker
### 1.Hướng dẫn cài đặt docker(Ubuntu 16.04)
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

### 2.Một số lệnh trên docker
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
docker run -it NAME:TAG /bin/bash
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

### 4.Build image 


### 3.Tham khảo
+ http://blog.appconus.com/2016/04/17/docker-cho-nguoi-moi-bat-dau-p2/
+ https://docs.docker.com/engine/reference/builder/
+ http://labs.septeni-technology.jp/technote/gioi-thieu-docker/


