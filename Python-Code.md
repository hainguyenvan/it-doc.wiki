### Truyền args trong python 
+ Tạo một file main.py có nội dung như sau 
```
__author__ = 'rombk'

import  sys

def main(path_File):
    print("Convert String to Json")
    print("Path file : "+path_File)

main(sys.argv[1])
```
+ Chạy file main.py
```
cd ROOT_MAIN.PY
$ main.py test
```

### 