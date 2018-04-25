### Dump file pcap
```
$ tcpdump -i eth0 -w FILE_NAME.pcap
```
### Copy file to server
```
$ scp USER@IP:FILE_NAME.pcap /home/rombk/Project
```
### Ref
* https://www.acunetix.com/blog/articles/using-logs-to-investigate-a-web-application-attack/