#### Update trong centos
```
sudo yum update
```

#### Kiểm tra phiên centos
```
cat /etc/redhat-release | grep -oE '[0-9]+\.[0-9]+'
```

#### Send file server CentOS
```
$ scp <localfile>username@tohostname:<remotefile>
```

#### Install Java 1.7
+ Tham khaỏ
  + http://tecadmin.net/steps-to-install-java-on-centos-5-6-or-rhel-5-6/
+ Install Java 1.7

#### Cài giao diện trên ContOS 7
```
# yum groupinstall "GNOME Desktop" "Graphical Administration Tools"
# ln -sf /lib/systemd/system/runlevel5.target /etc/systemd/system/default.target
```

#### Add gw
```
# route add default gw 192.168.0.1
```
#### Cấu hình mạng với CentOS 7
+ http://www.krizna.com/centos/setup-network-centos-7/

#### Grep port in CentOS
```
netstat -anp | grep 834
```


