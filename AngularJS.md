### 1. Giới thiệu AngularJS
AngularJS là một thư viện của JavaScript. Nó có các thành phần chính như sau 
+ **ng-app**: directive này định nghĩa và liên kết một ứng dụng AngularJS tới HTML.
+ **ng-model**: directive này gắn kết giá trị của dữ liệu ứng dụng AngularJS đến các điều khiển đầu vào HTML.
+ **ng-bind**: directive này gắn kết dữ liệu ứng dụng AngularJS đến các thẻ HTML.

### 2. Hello world với AngularJS
+ Tạo một file **index.hml**
```
<!DOCTYPE html>
<html>
<head>
	<title>AngularJS</title>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
</head>
<body>
	<h1> Hello World with AngularJS</h1>
	<div ng-app="">
		<p> Name :<input type="text" ng-model="name"></p>
		<p>Hello <span ng-bind="name"></span></p>
	</div>
</body>
</html>
```
### 3. Ng-init
+ ng-init: khởi tạo giá trị mặc định
+ Tạo một file **example_directive.html**
```
<!DOCTYPE html>
<html>
<head>
	<title>Example Directive</title>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
</head>
<body>
	<h1>Exmaple Directive</h1>
	<div ng-app="" ng-init="citys=[{locale:'en-VN',name:'Viet Nam'},{locale:'en-GB',name:'Vuong Quoc Anh'},{locale:'en-FR',name:'Phap'}]">
		<p> Name: <input type="text" ng-model="name"></p>
		<p> Hello <span ng-bind="name"></span></p>
		<p> List city :</p>
		<ol>
			<li ng-repeat="city in citys">
				{{'Name: ' + city.name + ' , Locale: ' + city.locale}}
			</li>
		</ol>
	</div>
</body>
</html>
```
4. Ng-Controller
+ Tạo một file **example_controller**
```
<!DOCTYPE html>
<html>
<head>
	<title>Example Controller</title>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
</head>
<body>
	<h1>Example Controller</h1>
	<div ng-app="appAngular" ng-controller="controlStudent">
		<p> Firt Name: <input type="text" ng-model="student.firtName"></p>
		<p> Last Name: <input type="text" ng-model="student.lastName"></p>
		<p> Full Name: {{student.getFullName()}}</p>
	</div>
	<script type="text/javascript">
		var appAngular = angular.module('appAngular',[]);
		appAngular.controller('controlStudent', function($scope){
			$scope.student = {
				firtName: "Hai",
				lastName: "Nguyen Van",
				getFullName: function(){
					return $scope.student.firtName + " " + $scope.student.lastName;
				}
			}
		});
	</script>
</body>
</html>
```
