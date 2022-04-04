# Lab 3.2 Segmentation 1
In this lab, we are going to segment our network by adding a new firewall and a new network (MGMT). We will relocate our log01 server to our new network to better protect it.

## WKS01
* Create a named user and add them to the local administrators group.  Change the hostname to wks01-yourname.  Reboot as necessary.
* go to wks01
```
* Edit settings
* Change network adapter 1 to LAN
* * 
* Go search
* Type in user
* Click add someone else to this PC
* * username = sarah
* * password = password
* * next
* click on sarah
* click change account type
* * change account type to admin
* * ok
* Go to search bar
* type in ethernet
* select change adapter settings
* click on ethernet0
* select properties
* select IPv4
* * IP Address:  172.16.150.50
* * Netmask:  255.255.255.0
* * Gateway:  172.16.150.2
* * DNS:  172.16.150.2
* * * 
* Go to about PC
* Select rename this PC
* Rename PC to wks01-sarah
* click restart now
```


## fw01 - LAN Configuration
* In a previous lab, you created a NAT source rule 10 for the DMZ.   Create a new NAT source rule 15 for the LAN.  Don’t forget to forward any DNS request coming from your LAN interface in much the same way you did for your DMZ interface.  Refer to your previous lab for the correct vyOS syntax.
* Go to fw01
```
configure
set nat source rule 15 description "NAT FROM DMZ to LAN"
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
commit
save
#DNS forwarding:
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit
save
```

* Deliverable 1:  You will know you are successful when the following test passes.  Provide a screenshot similar (change the IP address) to the one below.  From WKS01:
* Go to wks01 and open command prompt
```
whoami
hostname
ping -n 1 champlain.edu
#Go to chrome
#type 172.16.50.3 in search bar, you should see the test page
```

## fw-mgmt
* The Management Firewall is going to separate the main LAN production network from the systems used by administrators to manage this network.  Your firewall might come with only one interface, so you will need to add another. You will configure them as shown below & delete any other interfaces if any are found.
* Go to fw-mgmt
* edit settings
* Set network adapter 1 to LAN
* Set network adapter 2 to MGMT
* Configuring Hostname:
```
configure
set system host-name fw-mgmt-sarah
commit
save
exit
```

Configure your fw-mgmt firewall's hostname with interface descriptions and interface addresses:
eth0:  LAN-172.16.150.3/24
eth1:  MGMT-172.16.200.2/28

Set interface descriptions
```
configure
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 description SEC350-LAN
set interfaces ethernet eth1 description SEC350-MGMT
commit
save
exit
show interfaces
```
Set eth0 & eth1 adresses   
```
configure
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28
commit
save
exit
show interfaces
```
Set default gateway and DNS server
```
configure
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
commit
save
exit
show interfaces
```

## log01
Since the DMZ is an awful place for a log server, we're gonna move it behind FW-MGMT to provide better protection.
* go to log01
* change network adapter 1 to MGMT
* use the nmtui
* * edit a connection
* * ens192
IP: 172.16.200.10/28
Gateway:  172.16.200.2
DNS: 172.16.200.2
*ok
*quit
*use the reboot command

## fw-mgmt NAT and DNS configuration
* At this point, all you will be able to do is ping your new default gateway from log01.  We need to configure fw-mgmt to provide NAT services for the SEC350-MGMT network in very much the same way we configured NAT for the DMZ and LAN networks on fw01.  Extrapolate from what you have already done on fw01 to:

* Create NAT source rules and DNS forwarding for the MGMT Network.
* go to fw-mgmt
```
configure
set nat source rule 10 description "NAT MGMT to LAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
commit
save
```
DNS forwarding: 
```
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
commit
save
#tried changing this to 150, but it didn't work
```

Deliverable 3.  On log01, provide a screenshot similar to the one below showing:
* go to log01
```
ping -c 1 172.16.200.2
ping -c 1 google.com
#failed
tracepath -m4 champlain.edu
```

## web01 to log01 fails
* A ping from web01 to your new wks01 IP Address fails. This is because the route is unknown. The answer lies in the fact that web01’s default gateway is not directly connected to the MGMT network, and has no idea how to route packets to it.  You can confirm this with a traceroute to 172.16.200.10. Packets just head right out of the network when they should turn right at 172.16.150.2, and go to the LAN interface of the fw-mgmt router. Time for another static route, but on the firewall this time.  
* on web01
```
ping -c1 172.16.200.10
```

## fw01 static route:
* Since the route from log01, which is now behind the mgmt firewall, is unknown, anything not on the mgmt network doesn't have a direct connectioon to mgmt. To allow devices to communicate with mgmt, set a static route.
* Allow packets through the LAN interface 
* on fw-mgmt
```
configure
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
commit
save
```
Deliverable 4.  A screenshot similar to the one below that shows a ping from web01 to log01.
* Go to web01
```
ping -c1 172.16.200.10
```

## logging
* On Web01
```
sudo nano /etc/rsyslog.d/sec350.conf
#Change both IP addresses to 172.16.200.10, leave the :1514
^x
y
sudo systemctl restart rsyslog
cat /etc/rsyslog.d/sec350.conf
```
* on fw01
```
configure
set system syslog host 172.16.200.10 facility authpriv level info
commit
save
sudo systemctl restart rsyslog
```

* on fw-mgmt
```
configure
set system syslog host 172.16.200.10 facility authpriv level info
commit
save
sudo systemctl restart rsyslog
```
on log01
```
sudo nano /etc/graylog/server/server.conf
#go to the line that says http_bind_address=127.0.0.1:9000, under that type
http_bind_address=172.16.200.10:9000
^x
y
sudo systemctl restart rsyslog
```


On log01, fw01, fw-mgmt, and web01
```
sudo systemctl restart rsyslog
```

Deliverable 5:  Provide a screenshot that shows your test from web01 AND the log displayed on graylog's new IP address 
* on web01
```
logger -t logtoMGMT This is a test message to log01 on MGMT
```
* Open wks01
* type 172.16.200.10:9000 into chrome

## mgmt01 - Server 2019
on mgmt01
* change network adapter 1 to mgmt 
* in search bar type in #sconfig
* select 2) Computer Name (aka HostName): mgmt01-sarah
* computer will restart, just redo the sconfig command
* select 3) Add local administrator: sarah
* select 8) Network Settings:
* * click 1
* * * select 1) Network Adapter Address (aka IP address):, Select static: 
* * * * IP Address=172.16.200.11
* * * * Subnet Mask=255.255.255.240
* * * * Default Gateway=172.16.200.2
* * * select 2) Set DNS Servers: DNS=172.16.200.2, skip alternate

Deliverable 6.  Using powershell on mgmt01, demonstrate the following and submit a screenshot similar to the one below:
* On mgmt01, log into sarah user
* Open powershell
```
hostname
whoami
ping -n 1 google.com
nslookup champlain.edu
curl 172.16.50.3
```

