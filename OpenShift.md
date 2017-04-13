## Cài đặt OpenShift(CentOS 7)
#### 1. Yêu cầu cần có **docker** 
+ Kiểm tra **docker**
```
$ docker info
```
+ [Cài đặt](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-centos-7) **docker**
```
# yum check-update
$ curl -fsSL https://get.docker.com/ | sh
# systemctl start docker
```
+ Kiểm tra **docker** đã chạy
```
# systemctl status docker

Output
● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2016-05-01 06:53:52 CDT; 1 weeks 3 days ago
     Docs: https://docs.docker.com
 Main PID: 749 (docker)
```
+ Cấu hình để **docker** được chạy mỗi khi server được khởi động
```
# systemctl enable docker
```
+ Chạy thử  **hello-world** với **docker**
```
# docker run hello-world

Output
Hello from Docker.
This message shows that your installation appears to be working correctly.
...
```
+ Tìm kiếm một **images** trên Docker Hub
```
# docker search centos
```

#### 2. 

## Tham khảo
+ https://www.clouda.ca/blog/general/openshift-on-centos-7-quick-installation/
+ http://sudhaker.com/10/install-the-latest-openshift-v3-on-centos-7-1
+ https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-openshift-origin-on-centos-6-5

## Note :
+ Thử nghiệm trên **CentOS** hoặc **RHEL**
+ [Cấu hình mạng CentOS 7](http://www.krizna.com/centos/setup-network-centos-7/)