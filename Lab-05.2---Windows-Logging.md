# Lab 5.2 - Windows Logging

* 💡Windows Logging is complex, if you look in any event log, you will notice right away that the verbosity of a Windows Application, Security or System Event is far greater than that of the humble syslog message.  Ingesting these logs into systems such as splunk or graylog is also an adventure in systems administration.  A suitable input needs to be configured in GrayLog and a log monitoring agent needs to be installed on GrayLog.

## Windows Time
* 🕐 Time is often an issue when a system uses Kerberos for authentication.  Time skew can prevent login and results in hard to debug errors.  For this reason, before you install ADDS/DNS, always, always make sure your server has an accurate source of time.  The server itself becomes the source of time domain joined systems.  The following illustrates the administrative commands necessary to make this happen.  For you motivated individuals, you can find the powershell equivalent.

* On mgmt01, open powershell, run as administrator
```
w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
net stop w32time
net start w32time
w32tm /resync
w32tm /query /source
```

## yourname.local
* 💡By this time in your Champlain career, you should be doing all of this domain work through powershell pasted from your remarkably complete tech journals.  If you don't have this yet, I would suggest you use this time to determine the commands required.
* Install Active Directory Domain Services and DNS services on mgmt01
* * Domain:  yourname.local
* * hostname: can remain as mgmt01
```
#on mgmt01, open server manager, select add roles and features
#Before you begin: next
#installation type: role based
#server selection: mgmt01
#server roles: Active Directory Domain Sevices, DNS
#features: none
#confirmation: restart if required

#after install finishes, click the flag, and click promote this server to a domain controller
#Active Directory Domain Services Configuration Wizard will pop up
#Deployment Configuration: 
##Select Add a new forest
##Domain: sarah.local
#Domain Controller Options: Password=Password123
#go with the preset settings and finish the install
#after mgmt01 reloads open powershell and type in
whoami
hostname
```

## LAN-TO-MGMT
* 💡In order to be a domain member system, an exceptional number of ports are needed to include a large number of port ranges that vary from connection to connection.  We will need to rely on our mgmt01's host based firewall for a good deal of enforcement where our stateful filtering falls short.
* Create a LAN-TO-MGMT firewall rule that allows 172.16.150.50 - 172.16.150.100 on LAN to initiate any connection with MGMT01 
* Ensure your MGMT-TO-LAN firewall allows established traffic back.
* join wks01 to your new domain (remember, it's always DNS)
go to fw-mgmt
```
set firewall name LAN-to-MGMT rule 20 action accept
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 20 source address 172.16.150.50-172.16.150.100 
configure
set firewall name MGMT-to-LAN rule 10 action accept
set firewall name MGMT-to-LAN rule 10 state established enable
commit
save
```

## Configure DNS on mgmt01
* Create Reverse Zones for LAN, MGMT and DMZ
* Create A and PTR records for
* * web01 (DMZ)
* * fw01(lan interface)
* * fw-mgmt(mgmt interface)
* * mgmt01 (A record should already be there)
* * wks01(A record should already be created)
* * log01 (mgmt)
```
* Go to mgmt01,  go to server manager, go to the DNS section, right click on MGMT01-SARAH, select DNS manager, right click reverse lookup zone, select new zone
* * * New Zone Wizard
* * Network ID = LAN=172.16.150, MGMT-172.16.200, DMZ=172.16.50
* TO add A records, select sarah.local on Forward Lookup Zones,  right. click, select new A record, select add accompanying PTR record
* * web01: Name: web01-sarah, IP Addr: 172.16.50.3
* * fw01: Name: fw01-sarah, IP Addr: 172.16.150.2
* * fw01: Name: fw01-sarah, IP Addr: 172.16.50.2
* * fw-mgmt: Name: fw-mgmt-sarah, IP Addr: 172.16.200.2
* * fw-mgmt: Name: fw-mgmt-sarah, IP Addr: 172.16.150.3
* * mgmt01 (A record should already be there)
* * wks01: Name: wks01-sarah, IP Addr: 172.16.150.50
* * log01: Name: log01-sarah, IP Addr: 172.16.200.10
```

* To join wks01 to your new domain
* On wks01
```
* Click on the magnifying glass
* type in etheret settings
* change adapter options
* click on ethernet0
* select properties
* double click Internet Protocol Version 4. (IPv4)
* Change the prefered DNS server to 172.16.200.11
```

* On log01, change the DNS server from the gateway to your mgmt01 IP address
```
* nmtui
* edit a connection
* ens192
* change the DNS server 172.16.200.11
```

* Deliverable 1.  From wks01, provide a screenshot similar to the one below that shows
* * hostname
* * your domain user name
* * forward lookup for fw01
* * champlain resolved by mgmt01
* * reverse lookup of log01
* * reverse lookup of fw-mgmt
* on wks01
```
hostname
whoami
nslookup fw01-sarah.sarah.local
nslookup champlain.edu
nslookup 172.16.200.10
nslookup 172.16.150.3
```

* Deliverable 2.  Provide a screenshot of navigating to graylog by hostname from mgmt01.  You should install a modern browser like chrome or edge on mgmt01 (note, chrome remote desktop works well on windows)
* Go to mgmt01, open chrome, type log01-sarah.sarah.local:9000 into the search bar
* In the search bar type syslog tcp

## Windows Event Logs->GrayLog
### Beats Input
* Some of you are familiar with filebeat and winlogbeat from internships or other classes.  We will use this same software here to forward windows security events generated on mgmt01 to Graylog.  Observe and duplicate the new input feed below.  Don't forget to allow 5044/tcp through log01's host based firewall
* Go to mgmt01, open chrome, type log01-sarah.sarah.local:9000 into the search bar
* In graylog, click the three lines in the right hand corner, click system, click inputs, click x, or type log01-sarah.sarah.local:9000 in chrome
* Click inputs, select beats, launch new inputs
* * title:winlogbeat

### Sidecar
* Sidecar is a windows agent that will run on mgmt.  It communicates with graylog over the winlogbeat input you just created.  It authenticates with an API token that you will need to generate.
* Go to mgmt01, open chrome, type log01-sarah.sarah.local:9000/system/sidecars into the search bar
* Create a token and save it to notepad
* Open powershell as administrator
```
mkdir C:\SEC350
cd C:\SEC350
wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe
./sidecar.exe /S -SERVERURL=http://log01-sarah.sarah.local:9000/api -APITOKEN=yourapitoken
###Registering and Starting the Service
cd 'C:\Program Files\Graylog\sidecar\'
./graylog-sidecar.exe -service install
./graylog-sidecar.exe -service start
```
* Graylog sidecar wizard
* * go to file explore
* * go to this pc
* * local disk
* * sec350
* * sidecar
* * * Change URL to the wizard http://log01-sarah.sarah.local:9000/api
* * * paste api token into section
* * * Install, Finish

###Sidecar configuration
* Go to file explore
* Type C:\Program Files\Graylog\sidecar\sidecar.yml into the search bar and open with notepad
* change server_url to "http://log01-sarah.sarah.local:9000/api
* paste the api token you created (the big string of numbers and letters) in between the quotes after server_api_token
* file, save

on log01
```
sudo firewall-cmd --zone=public --add-port=5044/tcp --permanent
sudo firewall-cmd --reload
```
* Sidecar wizard
* * go to file explore
* **  go to this pc
* * * local disk
* * * sec350
* * * sidecar
* * * * Change URL to the wizard http://log01-sarah.sarah.local:9000/api
* * * * paste api token into section
* * * * Install

Deliverable 3.  Provide a screenshot showing that mgmt01 has a running sidecar on it (it is not yet forwarding events)
* Click the three lines in the top right hand corner, click system, click sidecars, click x
* Click the blue configuration button
* Create configuration:  
* * Name it (i named it NicksSpecialSauce)
* * Click collector drop down menu, select winlogbeat on windows, click ok
* * under output.logslash, change the hosts log01-sarah.sarah.local
* * click the purple create button
* go to the Collector overview page, take a screenshoot

(Devin said to do this)On fw-mgmt, delete all firewalls with the either DMZ and WAN, we only need LAN and MGMT firewalls
```
delete firewall name DMZ-to-MGMT
delete firewall name DMZ-to-WAN
cdelete firewall name LAN-to-DMZ
delete firewall name MGMT-to-DMZ
delete firewall name WAN-to-DMZ
delete firewall name DMZ-to-LAN
delete firewall name MGMT-to-LAN rule 10
```

## Collector Configurations
* Before we can ship our first event log, we need to push create a configuration for winlogbeat, associate it with our sidecar and commit our configuration changes to our remote agent.  This feature is compelling in that we aren't configuring individual sidecar configuration at the client level.
* (we already did this when setting up our NicksSpecialSauce sidecar)
* Adjust the Collector such that it is configuring winlogbeat on the mgmt01 sidecar.
* * Go to the Collectors Administration pack,
* * click on the check box next to winlogbeat
* * select the configure drop down and configure NicksSpecialSauce,  confirm
* Show the messages that are flowing through this collector. (note, you can also view the messages from the beat input previously created)

* Deliverable 4.  Provide a screenshot showing some of the security events.  Later we will eliminate the collection of non security relevant logs.
* Go back to the main page of graylog (log01-sarah.sarah.local:9000), and take a screenshot of the messages
