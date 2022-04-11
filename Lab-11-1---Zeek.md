# Lab 11.1 - Zeek

* 💡Your company wants to be able to monitor the network traffic that goes into the DMZ and detect threats. Therefore, they assigned you the task of installing and configuring Zeek to be used for network monitoring and threat hunting.
* In this lab we will be using the Zeek (Bro) version that could be installed from the package manager and that is why it will be a couple of versions older than the latest release of Zeek. Please note that the name Zeek and Bro will be used interchangeably.

## Prerequisites and. Downloading and Installing Zeek

* on zeek box
* * change network adapter 1 to DMZ
* * change network adapter 2 to MGMT
```
# set user and hostname

hostnamectl set-hostname zeek-sarah

# Create a sudo user
sudo adduser sarah
sudo passwd sarah
sudo usermod -aG sudo sarah
sudo usermod -aG adm sarah

```
link to get rid of $ where user and hostname should be https://askubuntu.com/questions/388440/why-is-there-no-name-showing-at-the-command-line
```
getent passwd username
chsh -s /bin/bash
```
* * set IPs/interfaces
```
nano /etc/netplan/00-installer-config.yaml
network:
  ethernets:
    ens160:
      dhcp4: no
      addresses: [172.16.50.3/29]
      gateway4: 172.16.50.2
      nameservers:
        addresses: [172.16.50.2]
    ens192:
      dhcp4: no
      addresses: [172.16.200.13/28]
  version: 2
^x,y
sudo netplan apply
ip a
```
DNS and Firewall
* Make sure that your zeek system is able to reach the Internet, this would involve a DMZ-to-WAN rule for zeek that is wide open, you can disable it later.
* Create a DNS entry pointing to zeeks management ip address
* Create a firewall rule on edge01 that allows zeek to temporarily get to the internet
* on mgmt
```
* Go to server manager, go to the DNS section, right click on MGMT01-SARAH, select DNS manager, To add A records, select sarah.local on Forward Lookup Zones,  right. click, select new A record, select add accompanying PTR record
* * zeek: Name: zeek-sarah, IP Addr: 172.16.200.13
```

* on edge
```
configure
show firewall name DMZ-to-WAN rule 60
set firewall name DMZ-to-WAN rule 60 action accept
set firewall name DMZ-to-WAN rule 60 description "allow zeek to connect to the web"
set firewall name DMZ-to-WAN rule 60 source address 172.16.50.3
commit
save
```
## NTP
* Install the ntp apt package and configure the service to start on boot, then start it.
* verify ntp is working correctly using the command
* on zeek
```
sudo apt-get install ntp
# to check if ntp is enables: sudo systemctl is-enabled ntp
sudo systemctl enable ntp
ntpq -p #do this to verify that ntp is working
```

Deliverable 1.  Provide a screenshot similar to the one below that shows 
* You are accessing zeek via mgmt01 and SSH
* You have given zeek a hostname and a named user
* You can ping google.com
* You can issue an apt update as your named sudo user and it works.
* on mgmt, open putty, ssh 172.16.200.13
```
hostname
whoami
ping google.com
sudo apt update
```

## Installing Zeek
* on zeek
```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_20.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek
* Select the defaults if presented with any package configuration screens for Postfix.
```


### node.cfg
* on zeek
```
sudo nano /opt/zeek/etc/node.cfg
#make the contents look like the following

#[zeek]
#type=standalone
#host=localhost
#interface=eth0
(make sure this part is commented out)

#SEC350
[logger]
type=logger
host=zeek-sarah
#
[manager]
type=manager
host=zeek-sarah
#
[proxy-1]
type=proxy
host=zeek-sarah
#
[worker-1]
type=worker
host=zeek-sarah
interface=ens160
#
[worker-2]
type=worker
host=zeek-sarah
interface=ens192
^x,y
```

### networks.cfg
* Make sure you adjust the hostnames and the interfaces you are using for your DMZ and MGMT networks
* on zeek
```
sudo nano /opt/zeek/etc/networks.cfg
-comment out white lines
#SEC350 NETWORKS
172.16.50.0/29  SEC350-DMZ
172.16.200.0/28 SEC350-MGMT
^x,y
```

### json logging and log rotation
* Zeek and its predecessor Bro, log in a pipe delimited format which is kind of hard to read and even harder to parse.  We can change this default by modifying the local.zeek file.  Append the following to the end of the /opt/zeek/share/zeek/site/local.zeek file
* on zeek
```
sudo nano /opt/zeek/share/zeek/site/local.zeek
-scroll to the bottom of the file and add the following under the line that says # @load packages
@load policy/tuning/json-logs.zeek
^x,y
```
* Adjust the log rotation value in /opt/zeek/etc so that to rotates every 86400 seconds (once a day)
* on zeek
```
sudo nano /opt/zeek/etc/zeekctl.cfg
-go to the 'LogRotationInterval = 3600' line
-delete the 3600 and replace it with 86400
^x,y
```
### Adjusting root's PATH
* The following screenshot shows how to add /opt/zeek/bin to root's path.  The last line shown in the example .profile should be added to yours.  All zeek work needs to happen as the root user as nearly all actions are highly privileged
* on zeek
```
sudo -i
sudo nano .profile
-add the following line at the end of the file under the line that starts with mesg
export PATH=$PATH:/opt/zeek/bin
^x,y
pwd
tail -n 1 .profile
source .profile
echo $PATH
```

## Deliverable 2.  The following console session shows how to use zeekctl to "deploy" or new configuration.  Deploy your configuration and provide a screenshot showing the successful deployment similar to the one below.
* on zeek
```
zeekctl
deploy
status
```

## Zeek Local Logs
## Generating some noise (logs):
* On mgmt01, navigate to the website of your choice and do a nslookup of another site as illustrated in the following screenshot.
* on mgmg01
```
-open chrome
-type vermont.gov in serach bar
-open command prompt
nslookup bbc.com
```

## Deliverable 3.  Provide a screenshot that shows the entry of your dns lookup in the dns.log file similar to the one below.
* on mgmt
```
-putty into zeek
sudo -i
cd /opt/zeek/logs
ls -l current
cd current
ls
grep bbc.com dns.log
```

## Deliverable 4.  You should also be able to find the web host you went to (unless it was cached).  Provide a screenshot similar to the one below.
* on mgmt
```
grep vt.gov dns.log
```
💡The http.log used to be a great resource but as more and more sites begin to use ssl, you will not find to many useful thing here.

## Creating a GrayLog GELF input source
* This GELF input is using tcp/13514, this needs to be added to your centos firewall on log01.
* on log01
```
sudo firewall-cmd --zone=public --add-port=13514/tcp --permanent
sudo firewall-cmd --reload
```
* on mgmt01
```
-go to chrome
-type 172.16.200.10:9000/systems/inputs into search bar
-go to select input search bar, scroll to 'Gelf TCP', launch input, change the following inputs
--Title: Gelf Zeek
--Port: 13514
-save
```
## Create a new index on graylog called ZeekIDS
* An index is an elastic search index that allows us to segregate the management of messages into separate entities.
* on mgmt
```
-go to chrome
-type 172.16.200.10:9000/systems/inputs into search bar
-scroll down to local inputs, Gelf Zeek, Manage Extractors, get started
-Add extractor, message ID
-In a separate tab type 172.16.200.10:9000 into chrome bar

```