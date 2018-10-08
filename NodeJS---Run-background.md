## CMD
* Install forever by typing in the command line
```
# npm install forever -g
```
* Then use the following command to run a node.js script
```
$ forever start /path/to/script.js
```
* You are good to go. Additionally you can run
```
$ forever list
```
to see all the running scripts. You can terminate any specific script by typing
```
$ forever stop [pid]
```
where [pid] is the process ID of the script you will obtain from the list command. To stop all scripts, you may type
```
$ forever stopall
```
## Ref
* https://stackoverflow.com/questions/12701259/how-to-make-a-node-js-application-run-permanently