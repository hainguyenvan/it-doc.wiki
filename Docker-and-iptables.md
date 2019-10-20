# IPTABLES
## CMD
* Show rules by chain with line number
```
# iptables -L --line-numbers
```
* Remove rules of chain
```
# iptables -D INPUT 3
```
## Refs
* https://www.digitalocean.com/community/tutorials/how-to-list-and-delete-iptables-firewall-rules

# Docker and iptables
## CMD
* The following rule restricts external access to all IP addresses except 192.168.1.1
```
# iptables -I DOCKER-USER -i ext_if ! -s 192.168.1.1 -j DROP
```
* The following rule only allows access from the subnet 192.168.1.0/24
```
# iptables -I DOCKER-USER -i ext_if ! -s 192.168.1.0/24 -j DROP
```
* Range of IP addresses to accept using --src-range (Remember to also add -m iprange when using --src-range or --dst-range)
```
# iptables -I DOCKER-USER -m iprange -i ext_if ! --src-range 192.168.1.1-192.168.1.3 -j DROP
```
* DROP by IP
```
# iptables -I DOCKER -d 172.18.0.3 -j DROP
```
* DROP request loại trừ một số request đến từ các ip
```
# iptables -I DOCKER -d 172.18.0.3 -i ext_if ! -s 192.168.100.7 -j DROP
```
## Refs
* https://docs.docker.com/network/iptables/