### 1. Install SVN
+ Windows: https://tortoisesvn.net/downloads.html
+ Ubuntu: https://www.tutorialspoint.com/svn/svn_environment.htm
+ Create repository test: https://riouxsvn.com/

### 2. Command SVN
+ Test version SVN
```
$ svn --version
```
+ SVN - Checkout Process
```
$ svn checkout http://svn.server.com/svn/project_repo --username=tom
```
+ View more information about the repository
```
$ svn info
```
+ Test status file in SVN
```
$ svn status
```
+ Add this **one file** to the pending change-list
```
$ svn add FILE_NAME
```
+ Add this all file to the pending change-list
```
$ svn add -A
```
+ Commit file.If you omit -m option Subversion will bring up the text editor where you can type a multi-line message
```
$ svn commit -m "MESSAGE"
```
+ Checks the log message 
```
$ svn log
```
+ Reviewing the changes
```
$ svn diff
```
+ SVN revert
```
$ svn revert
```
+ SVN revert folder
```
$ svn revert -R FOLDER_NAME
```
+ Revert a committed revision

### 3. References
+ https://www.tutorialspoint.com/svn/index.htm
+ https://tortoisesvn.net/docs/nightly/TortoiseSVN_en/tsvn-cli.html

