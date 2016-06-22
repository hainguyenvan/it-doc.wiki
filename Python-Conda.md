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
+ Cài một package 
```
conda install beautifulsoup4
```

#### Ghỡ bỏ Anaconda
```
rm -rf ~/miniconda OR  rm -rf ~/anaconda
```
### 3.Export environment ra file
+ http://stackoverflow.com/questions/18640305/how-do-i-keep-track-of-pip-installed-packages-in-an-anaconda-conda-environment
+ Chay câu lênh sau 
```
conda env export --name test > environment.yml
```
+ Import environment file
```
conda env create -f path/to/environment.yml
```



### 4.Build một package

### 5.Tham khảo
+ http://conda.pydata.org/docs/download.html
+ Packages Anaconda : https://anaconda.org/

