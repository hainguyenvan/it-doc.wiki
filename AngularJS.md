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
### 4. Ng-Controller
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
### 5. Filter
+ Tạo một filer **example_filer.html**
```
<!DOCTYPE html>
<html>
<head>
	<title>Example Filter</title>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
</head>
<body>
	<h2>Example Filter</h2>
	<div ng-app="appAngular" ng-controller="controlStudent">
		<table border="0">
			<tr>
				<td>
					Firt Name:
				</td>
				<td>
					<input type="text" ng-model="student.firtName">
				</td>
			</tr>
			<tr>
				<td>
					Last Name:
				</td>
				<td>
					<input type="text" ng-model="student.lastName">
				</td>
			</tr>
			<tr>
				<td>
					Cost Course:
				</td>
				<td>
					<input type="text" ng-model="student.cost">
				</td>
			</tr>
			<tr>
				<td>
					Course:
				</td>
				<td>
					<input type="text" ng-model="course">
				</td>
			</tr>
		</table>
		</br>
		<table border="0">
			<tr>
				<td>
					Lowercase Full Name:
				</td>
				<td>
					{{ student.getFullName() | uppercase}}
				</td>
			</tr>
			<tr>
				<td>
					Full Name:
				</td>
				<td>
					{{ student.getFullName() | lowercase}}
				</td>
			</tr>
			<tr>
				<td>
					Cost Course:
				</td>
				<td>
					{{ student.cost | currency}}
				</td>
			</tr>
			<tr>
				<td>
					Course:
				</td>
				<td>
					<ul>
						<li ng-repeat="tmp in student.courses | filter: course | orderBy: 'point'">
							{{'Subject: ' + tmp.subject + ' , Point: ' + tmp.point}}
						</li>
					</ul>
				</td>
			</tr>
		</table>
	</div>
	<script type="text/javascript">
		var appAngular = angular.module("appAngular",[]);
		appAngular.controller('controlStudent',function($scope){
			$scope.student= {
				firtName: "",
				lastName: "",
				cost:"",
				courses: [
					{subject:'Subject 1', point:'9'},
					{subject:'Subject 2', point:'8'},
					{subject:'Subject 3', point:'10'}
				],
				getFullName: function() {
					return $scope.student.firtName + " " + $scope.student.lastName;
				}
			}
		});
	</script>
</body>
</html>
```
### 6. Table
+ Create file **example_table.html**
```
<!DOCTYPE html>
<html>
<head>
	<title>Example Table</title>
	<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.4/angular.min.js"></script>
	<style type="text/css">
		table, th , td {
			border: 1px solid grey;
		  	border-collapse: collapse;
		  	padding: 5px;
		}
		table tr:nth-child(odd) {
		  background-color: #f2f2f2;
		}
		table tr:nth-child(even) {
		  background-color: #ffffff;
		}
	</style>
</head>
<body>
	<h2>Example Create Table</h2>
	<div ng-app="appAngular" ng-controller="controlStudent">
		<table border="0">
			<tr>
				<td>
					Firt Name: 
				</td>
				<td>
					<input type="text" ng-model="student.firtName">
				</td>
			</tr>
			<tr>
				<td>
					Last Name: 
				</td>
				<td>
					<input type="text" ng-model="student.lastName">
				</td>
			</tr>
			<tr>
				<td>
					Full Name: 
				</td>
				<td>
					<input type="text" ng-model="student.getFullName()">
				</td>
			</tr>
			<tr>
				<td>
					Subject: 
				</td>
				<td>
					<table>
						<tr>
							<th>
								Full Name
							</th>
							<th>
								Test Point
							</th>
						</tr>
						<tr ng-repeat="course in student.courses">
							<td>{{course.subject}}</td>
							<td>{{cource.point}}</td>
						</tr>
					</table>
				</td>
			</tr>
		</table>
	</div>
	<script type="text/javascript">
		var appAngular = angular.module("appAngular",[]);
		appAngular.controller("controlStudent",function($scope){
			$scope.student = {
				firtName:'Hai',
				lastName:'Nguyen Van',
				courses:[
					{subject:'Subject1', point:'10'},
					{subject:'Subject2', point:'9'},
					{subject:'Subject3', point:'9'}
				],
				getFullName: function(){
					return $scope.student.firtName + ' ' + $scope.student.lastName;
				}
			}
		});
	</script>
</body>
</html>
```