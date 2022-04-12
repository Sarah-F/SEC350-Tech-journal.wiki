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
-type 172.16.200.10:9000/systems/indices into search bar
-create new index, change the following settings
--Title: ZeekIDS
--Descripition: Gelf Logs from the zeek ids server
--Index prefix: zeek
-save
```
## Create a Zeek IDS Stream
* A Stream allows us to receive messages from a log source and direct them to a specific index with rules.  Here's a screenshot that creates the stream and points it to our new Index.
*There will only be 1 rule.  If graylog sees a message from zeek with a field called tag with a value starting in zeek_, it will send this message to our index.
* on mgmt, continuing in the same page we left off from
```
on graylog, click the streams tab, click create stream, change/add the following settings
--Title: Zeek IDS Stream
--Descripition: Gelf Logs from the zeek ids server
--Index Set: ZeekIDS
--click box that says'remove mathches from 'All messages' stream' (add blue check mark)
-save
-scroll down to the newly created Zeek IDS Stream, click manage rules, click add stream rule, change/add the following settings
--Field: tag
--Type: match regular expression
--Value: zeek_*
-save
-click start stream
```

## Rsyslog on zeek
*💡We are going to leverage rsyslog to send json formatted files to graylog on log01.  There are several steps to go through to make this happen.  Another alternative would be filebeat which you might explore for your final project.
### rsyslog.conf
* rsyslog drops its permissions after launch to such an extent that it cannot actually see zeeks logs, change the PrivDropToGroup line in  /etc/rsyslog.conf so that rsyslog runs as zeek.
* on zeek
```
sudo nano /etc/rsyslog.conf
-scroll down to the '$PrivDropToGroup syslog' line and change syslog to zeek
^x,y
```
## rsyslog drop in file
* The following drop-in file is not for the faint of heart. It was modified from a legacy graylog content pack to work with json.  If you reuse (and hopefully improve) the file, make sure to adjust your destination host.
* on mgmt
```
open this link in chrome: https://raw.githubusercontent.com/gmcyber/sec350-share/main/rsyslog_00-zeek.conf
putty into zeek box
sudo -i
cd /etc/rsyslog.d 
sudo nano rsyslog_00-zeek.conf
-copy the contents of the github link and paste it into the rsylog_00-zeek.conf file
^x,y
sudo systemctl restart rsyslog
```

## Deliverable 5.  Restart and status rsyslog, you may have a few errors regarding files that are not yet able to be tracked because they don't exist.  Provide a screenshot similar to the one below.
* on zeek
```
sudo systemctl restart rsyslog
sudo systemctl status rsyslog
```

## Deliverable 6.  SSH from traveler to jump and then cat the ssh.log on zeek.  Provide screenshots similar to the ones below.  Even though SSH is a secure protocol, zeek can tell if the attempt was successful.
```
* on traveler
-putty into jump (use the edge. address, 10.0.17.117)
*on mgmt, putty into zeek
cd /opt/zeek/logs/current
cat ssh.log
```

## Extracting the json from the message field
* Head over to your new input, we are going to tell graylog to turn the json formatted syslog messages to something far more readable.
* on mgmt01
```
-go to chrome
-type 172.16.200.10:9000/systems/inputs into search bar
-scroll down to gelf zeek, click manage extractors
-in the add extractor section, click load message
-go to message, click extractor type, select JSON, scroll to the bottom, add an extracotr title: zeek_extractor123
---Make sure to set the extractor type to: JSON and the source field to: message.  Everything else is default.
```

## Displaying a zeek record in graylog
* Deliverable 7.  Here's a zeek message, whose json data was successfully extracted.  Provide a screenshot similar to the one below.
* on mgmt01
```
-go to chrome
-type 172.16.200.10:9000/streams into search bar
-scroll down and click on Zeek IDS Stream
```

## GrayLog TLS
* 🔒You may have noted the "lock" in the instructor's screenshots.  This next section is worth 1 point.  Backup your graylog server configuration before you begin.
* You will need to go through the key and csr generation process for log01 just like you did for nginx.  The following modifications were made to make graylog serve TLS instead of http on tcp/9000.
