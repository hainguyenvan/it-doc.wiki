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


