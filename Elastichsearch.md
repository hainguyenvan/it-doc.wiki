### Hướng dẫn cài đặt elastichsearch
+ Yêu cầu máy cần cài đặt Java 7
  + https://github.com/RomBK/IT/wiki/Java
+ Downloads elastich và giải nén 
```
https://www.elastic.co/products/elasticsearch
```
+ Chạy elastichsearch
```
cd ELASRICHSEARCH_ROOT/bin
$ ./elasticsearch
```
### Limit trong elastich
+ Chạy câu lênh sau 
```
{
  "query": {
    "bool": {
      "must": [
        {
          "match_all": {
          }
        }
      ],
      "must_not": [
      ],
      "should": [
      ]
    }
  },
  "from": 0,
  "size": 30
}
```
### Xóa dữ liệu trong **Elastichsearch**
```
curl -XDELETE 'http://localhost:9200/webpage/_query' -d '{"query" : {"match_all" : {} }}'
```