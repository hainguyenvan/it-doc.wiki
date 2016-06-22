### 1.Cài đặt conda
- Download Anaconda
```
http://conda.pydata.org/docs/download.html
```
- Di chuyển vào thư mục vừa download và chạy
```
bash Anaconda-latest-Linux-x86_64.sh
```
- Xét PATH cho Anaconda
```
gedit ~/.bashrc
export PATH="/home/richard/src/anaconda/bin:$PATH"
```
- Kiêm tra conda trên máy tính của bạn
```
conda --version
```

### 2.Một số câu lênh trên conda
#### Lệnh quản lý trên conda
+ Kiểm tra version hiện tại đang làm việc của conda
```
conda --version
```
+ Cập nhật version hiện tại
```
conda update conda
Proceed ([y]/n)? y
```
#### Lệnh về environments
+ Tạo một environments
```
 conda create --name test_python3 python=3
```
+ Chuyển environments
```
source activate test_python3
```
+ Kiểm tra environments đang làm việc 
```
conda info --envs
```
+ Chuyển về  environments mặc định(root)
```
source deactivate
```
+ Xóa một environments 
```
conda remove --name test_python3 --all
```
#### Lệnh quản lý packages
+ Hiển thị các gói trên một environments
```
conda list
```
+ Tìm kiếm một packages
```
conda search beautifulsoup4
```
+ Cài một package mới 
```
conda install --name bunnies beautifulsoup4
```

#### Ghỡ bỏ Anaconda
```
rm -rf ~/miniconda OR  rm -rf ~/anaconda
```



### 3.Tham khảo
+ http://conda.pydata.org/docs/download.html
+ Packages Anaconda : https://anaconda.org/

