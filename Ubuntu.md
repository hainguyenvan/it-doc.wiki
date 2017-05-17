### 1.Mốt số lệnh cơ bản trên Ubuntu
+ Lệnh kiểm tra version Ubuntu
```
lsb_release -a
```
+ Lệnh gửi file nên server 
```
rsync -avz -e 'ssh' /home/rombk/Downloads/fianlconfignutch/finalnucthconfig mvs@192.168.0.171:/home/mvs/Downloads/crawler
```
+ Lệnh ssh nên server
```
ssh USER_NAME@IP
```
+ Lệnh giải nén file tar.gz
```
tar -xvzf FILE_NAME
```
+ Lệnh giải nén file .zip 
```
sudo apt-get install unzip
unzip file.zip
```
+ Hướng dẫn tạo một screen
```
screen -S NAME_SCREEN
```
+ Lệnh xóa thư mục 
```
sudo rm -rf folderName
```
+ Tắt tường lửả trên Ubuntu
```
sudo ufw disable
```
+ Kiểm tra mở port trên Ubuntu
```
netstat -tulnp | grep PORT
```
+ Lệnh xem dữ liệu trên ổ cứng có đinh dạng NTFS
```
sudo ntfsfix /dev/sda2
```
+ Lệnh find trên Ubuntu
```
find / -type f -name "FILE_NAME"
```
+ Lênh kiểm tra mở port trên ubuntu 
```
# netstat -tlnp | grep 80
# kill ID
```
+ Lệnh tìm kiếm theo tên 
```
$ whereis NAME
```
+ Hướng dẫn cài đặt **Geany**
```
# apt-get update
# apt-get install geany
```

### 2.Cài đặt subline text trên ubuntu
+ Cài đặt Sublime-Text-2
```
sudo add-apt-repository ppa:webupd8team/sublime-text-2
sudo apt-get update
sudo apt-get install sublime-text
```
+ Cài đặt Sublime-Text-3
```
sudo add-apt-repository ppa:webupd8team/sublime-text-3
sudo apt-get update
sudo apt-get install sublime-text-installer
```
+ Câu lệnh tìm file
```
$ find / -name jni_md.h 2> /dev/null
```
### 3.Hướng dẫn cập nhật phiên bản Ubuntu 
+ Upgrade Ubuntu 14.04 to Ubuntu 16.04 – Server Upgrade
+ Tham khảo 
  + http://www.tecmint.com/upgrade-ubuntu-14-04-to-16-04/
+ Thực thi câu lệnh sau 
```
$ sudo apt-get update && sudo apt-get dist-upgrade
$ sudo init 6
$ sudo apt-get install update-manager-core
```
+ Sửa cấu hình file /etc/update-manager/release-upgrades
```
$ sudo vi /etc/update-manager/release-upgrades
thêm vào Prompt=lts
```
+ Thực thi câu lệnh sau 
```
$ sudo do-release-upgrade -d
$ sudo init 6
```


