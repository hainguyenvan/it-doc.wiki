## 1. Giới thiệu AngularJS
AngularJS là một framework có cấu trúc cho các ứng dụng web động. Nó có các thành phần chính như sau 
+ **ng-app**: directive này định nghĩa và liên kết một ứng dụng AngularJS tới HTML.
+ **ng-model**: directive này gắn kết giá trị của dữ liệu ứng dụng AngularJS đến các điều khiển đầu vào HTML.
+ **ng-bind**: directive này gắn kết dữ liệu ứng dụng AngularJS đến các thẻ HTML.

## 2. Hello world với AngularJS
+ Tạo một file **index.hml**
```
<!Doctype html>
<html>
   <head>
      <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
   </head>
   <body ng-app="apphello">
      <div ng-controller="controllerhello" >
         <h2> Hello {{hello.title}} !</h2>
      </div>
      <script>
         angular.module("apphello", [])
         .controller("controllerhello", function($scope) {
            $scope.hello = {};
            $scope.hello.title = "AngularJS";
         });
      </script>
   </body>
</html>
```
+ Bao thư viện AngularJS
Để khai báo JavaScript trong đoạn code của bạn, bạn có thể khai báo như sau:
```
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
```
+ Trỏ đến ứng dụng AngularJS
Phần tiếp theo là phần HTML chứa ứng dụng AngularJS. Cái này được thêm bởi thuộc tính ng-app tại tại phần tử root của HTML trong ứng dụng AngularJS. Bạn có thể hoặc thêm vào phần tử html hoặc trong phần tử body như sau:
```
<body ng-app="apphello">
</body>
```
+ Thành phần View trong AngularJS
View là thành phần sau:
```
<div ng-controller="controllerhello" >
   <h2> Hello {{hello.title}} !</h2>
</div>
```
**ng-controller** thông báo cho AngularJS là controller nào được sử dụng trong phần view. hello.title thông báo cho AngularJS ghi giá trị của model với tên hello.title vào phần HTML.
+ Thành phần Controller trong AngularJS
Controller là phần sau:
```
<script>
   angular.module("apphello", [])
   .controller("controllerhello", function($scope) {
      $scope.hello = {};
      $scope.hello.tile = "AngularJS";
    });
</script>
```