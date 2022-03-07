* Backed up my current fw01 configuration github
* Took vm snap shots
```
Old IP's:
DMZ: 172.16.50.x
LAN: 172.16.150.x
MGMT: 172.16.200.x
WAN: 10.0.17.x
fw-mgmt: 
172.16.150.3 (LAN)
172.16.200.2 (MGMT)
fw01:
10.0.17.117 (WAN)
172.16.50.2 (DMZ)
172.16.150.2 (LAN)
jump:
172.16.50.4 (DMZ)
log01:
172.16.200.10 (MGMT)
mgmt01:
172.16.200.11 (MGMT)
rw01:
10.0.17.17 (WAN)
web01:
172.16.50.3 (DMZ)
wks01:
172.16.150.50 (LAN)

New IP's:
traveler:
10.0.17.17 (WAN)
nginx:
172.16.50.5 (DMZ)
dhcp:
172.16.150.5 (LAN)
edge01:
10.0.17.117 (WAN) (eth0)
172.16.50.2 (DMZ) (eth1)
172.16.150.2 (LAN) (eth2)
```
* Created a script for jump box



Setup Nginx vbash
on fw01, for nginx setup
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginxSetup.vbash >> nginxSetup.vbash
sudo chmod +x nginxSetup.vbash
sg vyattacfg ./nginxSetup.vbash
```

Setup Nginx practive on jump
on jump
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginx.bash >> nginx.bash
sudo chmod +x nginx.bash
```
```
nano /etc/cloud/cloud.cfg
    #change preserve_hostname to true
```
* Change /etc/hosts as well to reflect the new hostname
```
cat /etc/hosts
#output should equal
127.0.0.1 localhost
127.0.1.1 nginx01-sarah
```

