# Lab 6.1 Port Forwarding and Jump Boxes

* 💣rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ.  A better alternative is to mask the presence of the DMZ altogether with NAT destination rules.

## Remove your static route from rw01
### Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network.
* on rw01, open terminal
```
sudo ip route show
sudo ip route del 172.16.50.0/29 via 10.0.17.117 dev ens160
ip route
sudo ip route show (or just ip route)
```
* Take a screenshot of the sudo ip route show command output

## Port Forwarding
* We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN.  Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01. 
* * The destination port refers to the port received by eth0 on fw1
* * The inbound interface is eth0/WAN
* * The address received is "translated" and forwarded to web01 port 80
* on fw01
```
configure
show nat source
set nat destination rule 10 description "HTTP->WEB01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
```

### Deliverable 2.  Provide a screenshot similar to the one below that shows a curl to your fw01's eth0 interface's IP address.
* on rw01, in terminal
```
curl http://10.0.17.117
```

## The Jump Box
* 💡A Jump Box is a system, normally exposing SSH, RDP or a VPN port to a less secure network.  It is typically located within a DMZ and is used as an initial access point for remote administration.  Once authenticated to the Jump Box, you can leverage its position in the network to pivot to internal systems.  It is regularly used in industry when someone needs network access.  The JumpBox needs to be resistant to Bruteforce password attacks and be watched like a hawk. It's access to internal networks should be restricted to what it needs and no more. We are going to deploy one of these to the DMZ for our external web admin to use when administering the web server.

### Deliverable 3.  Configure jump to have the following characteristics
* * DMZ Network
* * 172.16.50.4/29
* * secure champuser by changing the default password
* Provide a screenshot similar to the one below that shows the IP address, a ping to the DMZ gateway and a curl to jump's nextdoor neighbor, web01

* on jump box, click edit settings, change Network adapter 1 to DMZ
* open jump-SEC350-01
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
            addresses: [172.16.200.11]
^x, y
sudo netplan apply
sudo passwd champuser
ip a
ping -c1 172.16.50.2
curl 172.16.50.3
```
https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux

## Firewalls and SSH
* Adjust the firewalls rule from MGMT-TO-LAN and LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ.
* Create a passwordless account on rw01 for a new user (yourname) using only the public key for authentication.  This may require research on your part.
* 0n fw01
```
configure
show firewall name MGMT-TO-LAN 
show firewall name LAN-to-DMZ 
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.1-172.16.50.6
commit
save
```
```
* for firewall name LAN-to-DMZ rule 20, since a rule using port 22 is already created. we can just add the line of code i used, but if it wasn't there then I would have added the code..
* * set firewall name LAN-to-DMZ rule 30 action accept
* * set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.1-172.16.50.6
* * set firewall name LAN-to-DMZ rule 30 port 22
* * set firewall name LAN-to-DMZ rule 30 protocol tcp
* * set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11
* * commit
* * save
```

* on mgmt01, open powershell with admin privileges, ssh to web01 and jump
```
ssh sarah@172.16.50.3
exit
ssh champuser@172.16.50.4
exit
```
* Passwordless account
* on rw01, open terminal
```
sudo adduser sfor -disabled-password
#to test if it worked
sudo su - sfor
exit
cd /home/sarah/.ssh
ls
#ssh-copy-id champuser@10.0.17.117
```
* on jump
```
sudo nano. /etc/ssh/sshd_config
#find the PasswordAuthentication yes line and change the yes to no
```

## Port Forward TCP/22 -> Jump
* Create a port forward for tcp/22 on the firewall and have it redirected to jump
* Adjust WAN-TO-DMZ to allow SSH into jump
* Attempt your SSH.  You might get this message shown below.  There is a good reason for it.

* Create a port forward for tcp/22 on the firewall and have it redirected to jump
* on fw01
```
configure
show nat
set nat destination rule 30 description "Port Forward: ssh to jump"
set nat destination rule 30 destination port 22
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol tcp
set nat destination rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 22

commit
save
``` 
* https://support.vyos.io/en/kb/articles/nat-principles

* Adjust WAN-TO-DMZ to allow SSH into jump
* on fw01
```
configure
show firewall name WAN-to-DMZ
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 description "Allow WAN to ssh to jump"
set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 30 destination port 22
set firewall name WAN-to-DMZ rule 30 protocol tcp
commit
save
```

* Attempt your SSH.  You might get this message shown below.  There is a good reason for it.
* on rw01
```
ssh champuser@10.0.17.117
```
* 💡Remember, you logged into fw01 using ssh earlier in the semester. We are now logging into the same address but that connection is going to another server now (with a different SSH public key).  That is why you get the warning.
* The Fix is to remove the invalid known_hosts file
* on rw01
```
sudo -i
ls /root/.ssh/known_hosts
rm /root/.ssh/known_hosts
ssh champuser@10.0.17.117 (don't use sudo)
```
### Deliverable 4.  Provide a screenshot similar to the one above that shows a passwordless login from rw01 to jump via tcp/22 directed to fw01's eth0 IP address.

## Create an account for the internal admin
* So the external user gets into jump using an ssh key, you will still want to manage jump via SSH from mgmt01.  Make sure you have a named administrative user so you can login as something other than champuser.
* on jump
```
cd
sudo adduser sarah
sudo usermod -aG sudo sarah
```


## Send Authentication Events to GrayLog
### Deliverable 5.  Configure jump to send auth and authpriv events to GrayLog and provide a screenshot that shows authentication events from jump within your GrayLog interface.  Note, the following client drop in file works well (Don't forget to enable high precision timestamps)  Try an invalid login followed by a successful key based login as shown.  And finally the invalid ssh and valid ssh logged in graylog
* on jump
```
cd /etc/rsyslog.d
sudo nano sec350.conf
auth,authpriv.*@172.16.200.10:1514;RYSYLOG_SyslogProtocol23Format
^x, y
sudo systemctl restart rsyslog
```
* on rw01
```
ssh booger@10.0.17.117
ssh champuser@10.0.17.117
exit
```
* on mgmt01, go to chrome,  type log01-sarah.sarah.local:9000 into the search bar, take a screenshot of the graylog messages



