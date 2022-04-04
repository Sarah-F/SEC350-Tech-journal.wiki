# Lab 5.1 - Logging Firewall Traffic 
* 💡In this lab we are going to begin pushing firewall deny logs from both fw1 and fw-mgmt to GrayLog running on log01.  We will leverage GrayLog to inform our firewall traffic management decisions.
* Get in the habit of accessing configured systems through SSH, it is far more realistic to do it this way as you will very rarely hang out in the server room with web servers, firewalls and proxies.
* You may need to tweak your firewall listening addresses.  In the screenshot below, we've eliminated the WAN listener and added one on LAN

## Accessing Firewall 1 from MGMT
* go to fw01
```
configure
show service ssh
#if stuff is there, delete it
delete service ssh listen-address
set service ssh listen-address 172.16.150.2
set service ssh loglevel verbose
commit
save
show service ssh
```

* Deliverable 1.  Provide a screenshot similar to the one below that shows ssh access from mgmt01 to fw01.
* on mgmt1, using powershell ssh into fw01
```
ssh vyos@172.16.150.2
```

## Logging of Firewall denied traffic.
* 💡Tailing /var/log/messages on fw01 and fw-mgmt is not as effective as evaluating these same logs in GrayLog.
#### fw01
* Deliverable 2.  Let's manually verify log flow between fw01 and log01.  Run the following logger message.  Note the -n and -P parameters.   This is often a great way to start before getting deep into rsyslog client configurations.  Provide screenshots of the logger command and the received message in GrayLog similar to those shown below.
* on mgmt, ssh'ed into fw01, in powershell
```
logger -n  172.16.200.10 -P 1514 -t testfromfw01 message in a bottle
```
* on mgmt01 open chrome, type in 172.16.200.10:9000 in chrome bar, take a screenshot of the logger command in the powershell and in the graylog messages output

* on mgmt, ssh'ed into fw01, in powershell
```
configure
show system syslog host
#if stuff is there, delete it
delete system syslog host
set system syslog host 172.16.200.10
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
commit
save
show system syslog host
sudo systemctl restart rsyslog
```

* Deliverable 3:  Use rw01 to attempt an ssh connection to web01.  This should fail and produce WAN-TO-DMZ firewall logs.  Provide a screenshot of those logs displayed in GrayLog similar to the screenshot below. 
* on rw01, go to terminal
```
ssh root@172.16.50.3
^c
#this should fail
```
* go to mgmt, open chrome, type 172.16.200.10:9000, take a screenshot of the messages

#### fw-mgmt
* Make sure that fw-mgmt is only listening for ssh connections on it's MGMT interface.  Apply the same syslog configuration as that applied to fw01.
* Attempt an RDP session from wks1 to mgmt01.  This should fail.
* go to fw-mgmt
```
configure
show service ssh
#if stuff is there, delete it
delete service ssh listen-address
set service ssh listen-address 172.16.200.2
set service ssh loglevel verbose
commit
save
show service ssh
show system syslog host
#if stuff is there, delete it
delete system syslog host
set system syslog host 172.16.200.10
set system syslog host 172.16.200.10 facility kern level debug
set system syslog host 172.16.200.10 format octet-counted
set system syslog host 172.16.200.10 port 1514
commit
save
show system syslog host
sudo systemctl restart rsyslog
```
* go to wks1,
* Attempt an RDP session from wks1 to mgmt01.  This should fail.
* go to wks1, click magnifying glass, type rdp, in the computer section type 172.16.200.11
* open powershell
```
hostname
#output should say wks01-sarah
```

* Deliverable 4.  Provide a screenshot similar to the one below that shows the RDP activity being logged.  The source address should be wks01, the destination mgmt01 and the protocol should be RDP 3389/tcp.
* go to mgmt, open chrome, type 172.16.200.10:9000, it should show the graylog page, take a screenshot of the messages

## Allowing Management Traffic
* web01 remote administration from mgmt01
* Deliverable 5.  Attempt to login into web01 from mgmt01 via SSH.  This should fail.  Provide a screenshot of the failed log within GrayLog similar to the one below
* on mgmt01, open powershell
```
(make sure you are no longer ssh'ed into fw01)
ssh sarah@172.16.50.3
^c
```
* ssh should fail
* go to mgmt, open chrome, type 172.16.200.10:9000, it should show the graylog page, take a screenshot of the messages

* Deliverable 6.  Allow ssh from your mgmt01 box to the web server.  Be specific on source and destination ip addresses.  Provide a screenshot of your working ssh connection from mgmt01 and web01
* go to fw-mgmt
```
#make firewall rule
configure
set firewall name MGMT-to-DMZ rule 10 action accept
set firewall name MGMT-to-DMZ rule 10 source address 172.16.200.11
set firewall name MGMT-to-DMZ rule 10 destination address 172.16.50.3
set firewall name MGMT-to-DMZ rule 10 destination port 22
set firewall name MGMT-to-DMZ rule 10 protocol tcp
commit
save
show firewall name MGMT-to-DMZ rule 10
#allow traffic
set firewall name DMZ-to-MGMT rule 1 action accept
set firewall name DMZ-to-MGMT rule 1 state established enable
commit
save
```
on fw01
```
configure
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 20 destination port 22
set firewall name LAN-to-DMZ rule 20 protocol tcp
commit
save
```
* troubleshooting (can ignore for scripts)
```
on fw-mgmt
tail -f /var/log/messages | grep LAN
on fw01
tail -f /var/log/messages | grep DPT=22
tail -f /var/log/messages | grep DPT=22
```

on fw-mgmt
```
configure
show nat
#if stuff is there, delete it
delete nat source rule 10
commit
save
```

went to wks1 and closed chrome


* go to mgmt01
* open powershell
```
ssh sarah@172.16.50.3
```

## Allowing Network Time Protocol
* 💡As we immerse ourselves into network denied traffic we will quickly realized that web01 really wants to know what time it is.  We have very restrictive firewall rules from WAN-TO-DMZ but they need to be relaxed for some classes of traffic such as NTP.

* Deliverable 7.  Hunt down and provide a screenshot for the denied traffic we are talking about.  The screenshot below shows a method for searching the udp input stream for a dropped NTP request.
* go to mgmt, open chrome, type 172.16.200.10:9000, it should show the graylog page, take a screenshot of the messages

* Create a DMZ-TO-WAN rule that allows web01 to connect to 123/udp, ensure that established connections are allowed back in again via the WAN-TO-DMZ rule.
on fw-mgmt
```
configure
set firewall name DMZ-to-WAN rule 10 description "allow web01 to update network time"
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 destination address 172.16.50.3
set firewall name DMZ-to-WAN rule 10 source port 123
set firewall name DMZ-to-WAN rule 10 protocol udp
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
commit
save
```

on fw-01
```
configure
```
configure
set firewall name DMZ-to-WAN rule 10 description "allow web01 to update network time"
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3
set firewall name DMZ-to-WAN rule 10 destination port 123
set firewall name DMZ-to-WAN rule 10 protocol udp
set firewall name WAN-to-DMZ rule 20 action accept
set firewall name WAN-to-DMZ rule 20 state established enable
commit
save
```

* Deliverable 8.  Within your SSH session from mgmt01->web01, determine the state of connectivity with NTP peers.  Provide a screenshot similar to the one below.  If you have zeros under stratum, poll, reach, lastRX it means you are not synchronized.  Try restarting the chronyd service.
* On mgmt01, in powershell, in the ssh from mgmt01->web01
```
sudo systemctl restart chronyd
sudo chronyc.sources

```
link about chrony info: https://www.tecmint.com/install-chrony-in-centos-ubuntu-linux/
