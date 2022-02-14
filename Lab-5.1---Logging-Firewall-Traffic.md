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
delete service ssh listen-address 0.0.0.0
delete service ssh listen-address 10.0.17.117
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