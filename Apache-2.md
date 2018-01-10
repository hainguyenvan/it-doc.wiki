## 1. Install in Windows
**Configuring Apache Web Server**
+ Create a new folder in C Drive name it "apache" extract the Apache httpd zip file you've downloaded to anywhere on your computer and then copy all files and folders over into "c:\apache"
Navigate to "c:\apache\conf" folder, double click "httpd.conf" to open it.
+ Find the Server Root:
```
ServerRoot "c:/apache24"
```
Change it to:
```
ServerRoot "c:/apache"
```
+ The next line is: Server Admin
```
ServerAdmin admin@example.com"
```
+ Change it to:
```
ServerAdmin admin@localhost
```
+ The next line is: Server Name
```
#ServerName www.example.com:80
```
+ Un-comment the line and replace www.example.com with localhost:
```
ServerName localhost:80
```
+ The next lines: DocumentRoot and Directory
```
DocumentRoot "c:/apache24/htdocs"
<Directory "c:/apache24/htdocs">
```
+ Change the path to:
```
DocumentRoot "c:/apache/htdocs"
<Directory "c:/apache/htdocs">
```
+ The next line is: cgi-bin Directory
```
<Directory "c:/apache24/cgi-bin">
```
+ Change it to:
```
<Directory "c:/apache/cgi-bin">
```
Save the configuration file.
**Installing Apache**
Run Command Prompt as Administrator
Navigate to the Apache bin folder
+ Type in "cd \apache\bin" and then press Enter
+ Type in "httpd -k install" to install the Apache service
+ Type in "httpd -k start" to start the Apache Server
+ Type in "httpd -k shutdown" to stop the Apache Server

**Deploy web page**
Line 179, set the root:
```
DocumentRoot "D:/WebPages"
```
and line 204:
```
<Directory "D:/WebPages">
```

### Ref
+ https://howtoinstallprograms.blogspot.com/2016/03/how-to-install-apache-on-windows-10.html