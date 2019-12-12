# SSH with Google Cloud Public/Private Key

## Create private key and public key
* https://github.com/hainguyenvan/it-doc/wiki/SSH-Public-Key-Authentication

## Add KEY.pub to google cloud
* Click to edit
* SSH Key

## Open port 22
* Select the instance and click edit.
* Find Custom metadata option and Click Add item and Type **startup-script** as a key and Copy and past the command **sudo ufw allow ssh** as a value. This command will enabled port 22 for SSH.
* Click save
* Click **RESET** on the top of the page. After rebooting the instance you should be able to SSH again

## SSH
* Run commands
```
$ ssh -i KEY_FILE USER@IP
```

# Refs
* https://github.com/hainguyenvan/it-doc/wiki/SSH-Public-Key-Authentication
* https://serverfault.com/questions/953290/google-compute-engine-ssh-connect-to-host-ip-port-22-operation-timed-out
* https://www.youtube.com/watch?v=JGcW1QdEQGs