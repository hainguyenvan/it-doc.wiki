#### Cài đặt git
+ Tham khảo
https://git-scm.com/

#### Hướng dẫn cài đặt git
+ Chạy câu lệnh sau
```
# sudo apt-get update
# sudo apt-get install -y git
```

#### Git Configuration
```
$ git config --global user.name "hainv"
$ git config --global user.email hainv@example.com
```
#### Git clone
```
git clone https://github.com/p/repo.git
```
#### Bỏ xác thực sslVerify
```
git config --global http.sslVerify "false"
```

#### Sửa đổi message đã commit trên git 
+ Tham khảo:https://blog.ajduke.in/2014/02/20/changing-commit-message-in-git/
+ Thực hiện câu lệnh sau 
```
$ git rebase -i COMMIT_ID
```
+ Thay đổi 
```
pick -> reword
```
+ Thực hiện câu lệnh sau 
```
$ git push -f origin BRANCH_NAME
```

#### Xoa commit tren git 
+ http://stackoverflow.com/questions/1338728/delete-commits-from-a-branch-in-git

#### Edit commit in local
```
git reset HEAD~
```
#### Create patch
```
$ git diff HEAD [File_Name]
or
$ git diff > mypatch.patch
```
#### Apply patch
```
$ git applly [File_Name]
```
#### Reset những file đã add
```
$ git reset HEAD FILE-NAME
```
#### Tag
* Tag có thể hiểu như là đánh version cho một phiên bản code
* Hiển thị list tag
```
$ git tag
or
$ git tag -l "v1.8.5*"
```
* Tạo tag
```
$ git tag -a v1.1 -m "my version v1.1"
```
* Sharing Tags
```
$ git push origin v1.1
```
#### Branch
* Create a new branch
```
$ git branch NAME-BRANCH
```
* Hiển thị danh sách các branch
```
$ git branch -l
```
* Xóa một branch
```
$ git branch -d NAME-BRANCH
or
$ git push origin --delete BRANCH-NAME
```



