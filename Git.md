#### Cài đặt git
+ Tham khảo
https://git-scm.com/

#### Huong dan cai dat git
+ Chay cau lenh sau 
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
#### Bo xac thuc sslVerify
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



