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



## Setup Nginx vbash
* on fw01, for nginx setup
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginxSetup.vbash >> nginxSetup.vbash
sudo chmod +x nginxSetup.vbash
sg vyattacfg ./nginxSetup.vbash
```

## Setup Nginx practive on jump 
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginx.bash >> nginx.bash
sudo chmod +x nginx.bash
sudo ./nginx.bash
```
#if the curl command has all zeros
```
ls /etc/netplan
sudo cat /etc/netplan/00-installer-config.yaml
sudo nano /etc/netplan/00-installer-config.yaml
  change text inside nano to...
  network:
    version: 2
    renderer: networkd
    ethernets:
       ens160:
          dhcp4: false
          addresses: [172.16.50.4/29]
          gateway4: 172.16.50.2
          nameservers: 
            addresses: [172.16.50.2]
^x, y
sudo netplan apply
```

* commands to activate internet on jump
* on edge/fw01
```
configure
set firewall name DMZ-to-WAN rule 50 action accept
set firewall name DMZ-to-WAN rule 50 description "Allow jump on the internet"
set firewall name DMZ-to-WAN rule 50 source address 172.16.50.4
commit
save
```
* Change /etc/hosts as well to reflect the new hostname
```
sudo nano /etc/hosts
#change first two lines to look line stuff in cat output below
cat /etc/hosts
#output should equal
127.0.0.1 localhost
127.0.1.1 nginx01-sarah
```

* on fw01
* sudo nano nginx.vbash
* change the rule numbers from 10,20,30. to 40,50,60 and chang 50.5 to 50.4
* on mgmt, open chrome,  type 172.16.50.4 in the search bar


# Ubuntu DHCP Server
You can also practice this on jump, just move it to LAN, change the IP to something else and see if you can get wks01 to use dhcp services for IP, Netmask, Gateway and DNS settings.  Make sure to reset wks01 to static.  Research how to configure the DHCP server to log to local syslog and then adjust your local rsyslog configuration to send DHCP lease information to graylog on UDP/1514.

Traveler is a Windows System
You should research how to create a keypair using powershell or putty and make sure you can adjust jumps authorized_keys file to use your new windows public key.

Deliverable 3.  Practice this on either mgmt01 or wks01.  Figure out how to create a keypair using either powershell or PuTTY, transfer the public portion to one of your linux systems and demonstrate a passwordless login from windows to a linux system.

* look at lab 6-1
Passwordless account
on rw01, open terminal
sudo adduser sfor -disabled-password
#to test if it worked
sudo su - sfor
exit
cd /home/sarah/.ssh
ls
#ssh-copy-id champuser@10.0.17.117
on jump
sudo nano. /etc/ssh/sshd_config
#find the PasswordAuthentication yes line and change the yes to no
