# Lab 4.2 Network Firewalls 1
* In this lab we are going to shut down and then manage traffic between the LAN, DMZ,WAN and MGMT Networks.  The initial configuration of fw01 will be illustrated in detail, but you will need to use that information to configure fw-mgmt.

## Prerequisites
* rw01 can ping web01, rw01 can browse to web01
* web01 can ping wks01 (you will likely need to create a windows firewall rule to allow in ICMP)
* web01 can ping log01
* log01 can ping wks01 and web01


To create the windows firewall rule to allow in ICMP
* on wks01, open powershell as admin
```
netsh advfirewall firewall add rule name="ICMP Allow incoming V4 echo request" protocol="icmpv4:8,any" dir=in action=allow
```

## Updating the Firewalls
* 💣There is both promise and peril in using the latest bleeding edge version of vyos and other operating systems.  There was a logging flaw in the default vyos image for Spring 2022.  We will update the vyos image to one that works.  This section covers how to do so.
* on fw01 
```
#exit config mode
add system image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso
#follow all defaults
reboot
```
* on fw-mgmt
```
#exit config mode
add system image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso
#follow all defaults
reboot
```
## Configuring fw01
* Create and link firewall zones to interfaces (eth0, eth1, eth2)
* Go to fw01
```
configure
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit
save
```

* Note: as soon as you create and commit a zone, your traffic between zones will be stopped.  All your previous test should fail except for:log01 ping to wks01

* Deliverable 1:  Why do you think that the ping from log01(SEC350-MGMT) to wks01(SEC350-LAN) still works? Because we already set up rip routing for fw01 in lab 4.1.

* 💡Right now, fw01 is locked up tight!  We now need to create firewall rules that cover zone to zone traffic (both directions!).  We also need to begin logging traffic that is dropped, so that we can begin testing and allowing that traffic necessary for our small enterprise.

## WAN and DMZ
* Observe and repeat the following commands.  In the illustration below, we have created firewalls for WAN to DMZ and DMZ to WAN, we are going to lock them down with a default drop directive, and we will log violations of the firewall rules.  We have also assigned firewalls to the respective direction of communication between zones.
* on fw01
```
configure
set firewall name WAN-to-DMZ default-action drop
set firewall name WAN-to-DMZ enable-default-log
set firewall name DMZ-to-WAN default-action drop
set firewall name DMZ-to-WAN enable-default-log
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
commit
save
```
* go to rw01
* Attempt to connect to web01 via rw01, it should fail
```
#sudo was not installed, I installed with the command: sudo apt install curl
curl http://172.16.50.3
^c
```
* go to fw01
* On fw01, monitor your firewall logs with the following command:
```
tail /var/log/messages | grep WAN
```

* There is lots of good troubleshooting data here! This screenshot indicates that the default drop rule for WAN-TO-DMZ via eth0 was invoked. The important information is the DPT (Destination Port) and DST (Destination Address).

* Deliverable 2:  Provide a screenshot showing a [WAN-TO-DMZ-default-D]  log entry.
* take a screenshoot of the output of the tail /var/log/messages | grep WAN command

* Allow http traffic from the WAN to the DMZ based web01 using the following syntax, remember you use your IP address for web01.
* on fw01
```
configure
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
commit
save
```
Try to connect again using the tail command, the connection should fail. This time the failure is due to another rule.  We need to explicitly tell the DMZ-TO-WAN firewall to allow authorized connections initiated from the WAN back out again.  The following rule shows the DMZ-TO-WAN default drop at work here.
* on fw01
```
tail /var/log/messages | grep DMZ
```

## Allowing established connections back out again
* on fwo1
```
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable
commit
save
show firewall name DMZ-to-WAN
```
Deliverable 3:  Take a screenshot similar to the one below that shows a failed wget followed by a successful one.  Make sure you've added a simple index.html banner as shown in #1.
* go to rw01
```
curl http://172.16.50.3
```
* take a screenshot of both the old curl and the new curl

## DMZ and LAN Traffic
* We are going to continue our firewalling by creating default firewalls for LAN and DMZ and link them to zone policies
* go to fw01
```
configure
set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN enable-default-log
set firewall name LAN-to-DMZ default-action drop
set firewall name LAN-to-DMZ enable-default-log
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
```
* Right now we have firewalls whose only rules are to drop everything.  We are now going to use debugging techniques shown earlier to find out why our syslog traffic doesn’t work between DMZ and LAN (actually MGMT, but fw01 does not know about the MGMT network, just the LAN).

* Try to send a syslog message to log01 from web01 while you are tailing /var/log/messages for kernel messages with the word LAN. (Protip, if you enabled ssh on fw01, you can still ssh in)  Remember, we changed our destination port for user messages to 1514 UDP.
* on web01
```
pwd
logger -t testfw1 message to log01
logger -t testfw1 message to log01
```
* on fw01
```
tail -f /var/log/messages | grep LAN
```
* Deliverable 4:  Provide a screenshot similar to the one above of /var/log/messages on fw01 that shows a drop message like the one below, make sure you select the message that indicated PROTO=UDP and DPT=1514.
* * Provide of screenshot of web01 and fw01s logger and tail

* Knowing what you know now, add a firewall rule 10 to the DMZ-TO-LAN firewall that allows UDP 1514 to go between DMZ to LAN.
* on fw01
```
configure
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514
set firewall name DMZ-to-LAN rule 10 protocol udp
commit
save
```
* Try your web01 logger test again.
* on web01
```
logger -t testfw1 message to log01
```
* on fw01
```
tail -f /var/log/messages | grep LAN
```

* Deliverable 5:  Take a screenshot of your successful log message displayed in graylog
* on rw01
* * type 172.16.200.10:9000 into chrome bar