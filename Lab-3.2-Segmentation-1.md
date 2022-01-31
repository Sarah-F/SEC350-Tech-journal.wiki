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
```configure
set system host-name fw-mgmt-sarah
commit
save
exit
```