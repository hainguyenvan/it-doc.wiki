### Command linux 
+ The command less writes the contents of a file onto the screen a page at a time.
```
less FILE_NAME
q: quit
```
+ The head command writes the first ten lines of a file to the screen.
```
head FILE_NAME 
or
head -5 FILE_NAME 
```
+ The tail command writes the last ten lines of a file to the screen.
```
tail FILE_NAME
```
+ It searches files for specified words or patterns
```
grep CONTENT_SEARCH FILE_NAME
```
+ Grep ignore upper/lower case distinctions
  + -v display those lines that do NOT match 
  + -n precede each matching line with the line number 
  + -c print only the total count of matched lines 
```
grep -i science science.txt
```

