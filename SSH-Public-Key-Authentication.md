# Setup
* Create key rsa
```
$ ssh-keygen -t rsa
$ mv KEY_RSA KEY_RSA.pub /home/USER/.ssh
$ chmod 700 ~/.ssh
$ chmod 600 ~/.ssh/id_rsa
```
* Install key rsa in server
```
$ scp KEY_RSA.pub root@IP:/home/USER/.ssh
$ cat id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod 700 ~/.ssh
$ chmod 600 ~/.ssh/authorized_keys
$ rm id_rsa.pub
```

# Refs
* https://serverpilot.io/docs/how-to-use-ssh-public-key-authentication