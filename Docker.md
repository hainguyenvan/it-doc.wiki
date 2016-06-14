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