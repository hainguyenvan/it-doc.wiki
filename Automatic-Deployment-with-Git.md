## Setup
### Setup hooks
* Create folder **automatic**
```
$ mkdir automatic
$ git init --bare
```
* Create the file 'post-receive' by typing
```
$ cd hooks
$ touch post-receive
```
* Add content files **post-receive**
```
#!/bin/bash

target_branch="master"
working_tree="PATH_TO_DEPLOY"

while read oldrev newrev refname
do
    branch=$(git rev-parse --symbolic --abbrev-ref $refname)
    if [ -n "$branch" ] && [ "$target_branch" == "$branch" ]; then
    
       GIT_WORK_TREE=$working_tree git checkout $target_branch -f
       NOW=$(date +"%Y%m%d-%H%M")
       git tag release_$NOW $target_branch
    
       echo "   /==============================="
       echo "   | DEPLOYMENT COMPLETED"
       echo "   | Target branch: $target_branch"
       echo "   | Target folder: $working_tree"
       echo "   | Tag name     : release_$NOW"
       echo "   \=============================="
    fi
done
```
+ Set permissions files **post-receive**
```
$ chmod +x post-receive
```
### Config git localhost
* Run command
```
$ cd PROJECT
$ git remote add deploy ssh://USER_NAME@IP_SERVER/$PATH/automatic
```
* Deploy to server
```
$ git push deploy master
```
## Ref
* https://www.digitalocean.com/community/tutorials/how-to-set-up-automatic-deployment-with-git-with-a-vps
* https://gist.github.com/lemiorhan/8912188
* https://www.digitalocean.com/community/tutorials/how-to-use-git-hooks-to-automate-development-and-deployment-tasks
