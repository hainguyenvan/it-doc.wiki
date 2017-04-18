## Cài đặt OpenShift(CentOS 7)
#### 1. Caì đặt **docker**
+ Cài đặt docker
```
yum install docker wget vim
```
+ Thêm cấu hình vào **/etc/sysconfig/docker**
```
# INSECURE_REGISTRY='--insecure-registry'
to
INSECURE_REGISTRY='--insecure-registry 172.30.0.0/16'
```
+ Restart docker
```
# systemctl restart docker
```
+ Kiểm tra status docker
```
# systemctl status docker
```

#### 2. Cài đặt **OpenShift**
+ Cấu hình **/etc/hosts**
```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
to
127.0.0.1   <HOSTNAME> localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```
+ Cài đặt openshift
```
$ cd /tmp
$ wget https://github.com/openshift/origin/releases/download/v1.3.0/openshift-origin-server-v1.3.0-3ab7af3d097b57f933eccef684a714f2368804e7-linux-64bit.tar.gz 
$ tar xf openshift-origin-server-*.tar.gz
$ cd openshift-origin-server-*
# mv k* o* /usr/local/sbin/
```
+ Tạo một file **/usr/local/bin/start_openshift.sh**
```
#!/bin/bash
cd /opt/openshift/
openshift start --public-master='https://<PUBLIC_IP>:8443' --master='https://<PRIVATE_IP>:8443'
```
+ Tạo một file **/etc/systemd/system/openshift.service**
```
[Unit]
Description=OpenShift Origin Server

[Service]
Type=simple
ExecStart=/usr/local/bin/start_openshift.sh
```
+ Chạy **OpenShift**
```
# chmod u+x /usr/local/bin/start_openshift.sh
# mkdir /opt/openshift/
# systemctl daemon-reload
# systemctl start openshift
```
+ Kiểm tra status openshift
```
# systemctl status openshift
```
+ Đăng ký một tài khoản openshift
```
$ export KUBECONFIG=/opt/openshift/openshift.local.config/master/admin.kubeconfig
$ export CURL_CA_BUNDLE=/opt/openshift/openshift.local.config/master/ca.crt
$ source /root/.bashrc
$ oc login -u system:admin
$ oadm policy add-scc-to-user hostnetwork -z router
$ oadm router
$ oadm registry
```
+ Thực thi câu lênh để thêm cấu hình vào firewal
```
# firewall-cmd --permanent --zone=public --add-port=80/tcp
# firewall-cmd --permanent --zone=public --add-port=443/tcp
# firewall-cmd --permanent --zone=public --add-port=8443/tcp
# firewall-cmd --reload
```
+ Truy cập vào địa chỉ :https://IP_SERVER:8443

## Tải images mặc định của **OpenShift**
+ Login vào **openshift**
```
# oc login
```
+ Tải images mặc
```
$ git clone https://github.com/openshift/openshift-ansible
# oc create -f \
    openshift-ansible/roles/openshift_examples/files/examples/v1.3/image-streams/image-streams-centos7.json \
    -n test

# oc create -f \
    openshift-ansible/roles/openshift_examples/files/examples/v1.3/xpaas-streams/jboss-image-streams.json \
    -n test

# oc create -f \
    openshift-ansible/roles/openshift_examples/files/examples/v1.3/db-templates -n test

# oc create -f \
    openshift-ansible/roles/openshift_examples/files/examples/v1.3/quickstart-templates -n test

# oc cluster up
```

## Một số lệnh cơ bản trong **OpenShift**
+ Liệt kê các images
```
# oc get all
```
+ Liệt kê các images đang chạy
```
# oc get -w
```

## Tạo một ví dụ với openshift
+ https://blog.openshift.com/create-build-pipelines-openshift-3-3/
+ https://www.youtube.com/watch?v=aQ3Nta2WR94

## Xóa file cấu hình **oc**
```
# rm -r~/.kube/config
```

## Tham khảo
+ https://www.clouda.ca/blog/general/openshift-on-centos-7-quick-installation/
+ http://sudhaker.com/10/install-the-latest-openshift-v3-on-centos-7-1
+ https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-openshift-origin-on-centos-6-5
+ https://docs.openshift.org/latest/welcome/index.html

## Note :
+ Thử nghiệm trên **CentOS** hoặc **RHEL**
+ [Cấu hình mạng CentOS 7](http://www.krizna.com/centos/setup-network-centos-7/)