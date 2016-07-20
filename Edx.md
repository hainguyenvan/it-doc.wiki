### Hướng dẫn cài đặt Edx(FullStack)
+ Tham khảo
  + https://openedx.atlassian.net/wiki/display/OpenOPS/Running+Fullstack

#### Cài đặt Virtualbox
+ Tham khảo
  + http://tecadmin.net/install-oracle-virtualbox-on-ubuntu/#
  + http://www.ubuntumaniac.com/2016/05/install-oracle-vm-virtualbox-5020-on.html
  + http://askubuntu.com/questions/693460/upgrading-virtualbox-from-4-3-to-5
+ Thực thi câu lệnh
```
sudo sh -c "echo 'deb http://download.virtualbox.org/virtualbox/debian xenial contrib non-free' >> /etc/apt/sources.list.d/virtualbox.list"
wget -q http://download.virtualbox.org/virtualbox/debian/oracle_vbox.asc -O- | sudo apt-key add -
sudo apt-get update
sudo apt-get install virtualbox-5.0
```
+ Kiểm tra Virtualbox
```
vboxmanage --version
```
+ Gỡ bỏ Virtualbox 
```
sudo apt-get remove virtualbox virtualbox-4.* virtualbox-5.0
sudo apt-get remove --purge virtualbox
sudo rm ~/"VirtualBox VMs" -Rf
sudo rm ~/.config/VirtualBox/ -Rf
sudo apt-get remove virtualbox-4*
sudo apt-get remove virtualbox-5*
```
+ Hoặc có thể cài đặt 
```
sudo apt-get -y install virtualbox
```

#### Cài đặt vagrant
+ Tham khảo  
  + https://www.howtoinstall.co/en/ubuntu/xenial/vagrant
+ Cài đặt Vagrant
```
sudo apt-get update
sudo apt-get install vagrant
```
+ Kiểm tra version Vagrant
```
vagrant -h
vagrant --version
```
+ Gỡ bỏ vagrant
```
sudo rm -rf /opt/vagrant
sudo rm -f /usr/bin/vagrant
```
+ Hoặc cũng có thể cài đặt 
```
wget https://releases.hashicorp.com/vagrant/1.8.0/vagrant_1.8.0_x86_64.deb
sudo dpkg -i vagrant_1.8.0_x86_64.deb
vagrant plugin install vagrant-vbguest
```



#### Cài đặt Edx 
+ Thực thi câu lệnh sau 
```
mkdir fullstack
cd fullstack
curl -L https://raw.githubusercontent.com/edx/configuration/named-release/dogwood/vagrant/release/fullstack/Vagrantfile > Vagrantfile
vagrant plugin install vagrant-hostsupdater
vagrant up
```
### Một số lỗi gặp phải khi cài đặt Edx 
+ Lỗi 
``` 
Error A box must be specified
```
==> Kiểm tra file **Vagrantfile**
+ https://raw.githubusercontent.com/edx/configuration/master/vagrant/release/fullstack/Vagrantfile

+ Lỗi khi cài đặt Vitualbox 
```
VBox on 14.04: Kernel driver not installed (rc=-1908) [duplicate]
```
==> Sửa
  + http://askubuntu.com/questions/498900/vbox-on-14-04-kernel-driver-not-installed-rc-1908
