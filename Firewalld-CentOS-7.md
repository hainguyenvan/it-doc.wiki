# CMD
* Check status
```
# systemctl status firewalld
```
* Disable firewalld
```
# systemctl disable firewalld
```
* Stop firewalld
```
# systemctl stop firewalld
```
* Show list ports open (Firewalld not check)
```
# firewall-cmd --list-ports
```
* Add port (firewalld not check)
```
# firewall-cmd --permanent --add-port=100/tcp
# firewall-cmd --reload
```
* Reload firewalld
```
# firewall-cmd --reload
```
# Refs
* https://www.liquidweb.com/kb/how-to-stop-and-disable-firewalld-on-centos-7/
* https://www.rootusers.com/how-to-open-a-port-in-centos-7-with-firewalld/