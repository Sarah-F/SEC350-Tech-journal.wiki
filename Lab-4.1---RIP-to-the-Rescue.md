# Lab 4.1 - RIP to the Rescue
* 💡Creating a NAT source Rule worked very well for LAN and DMZ connectivity to the WAN.  We will find however that implementing another Layer of NAT will reduce our own visibility into our network traffic requiring us to monitor NAT rules applied to outbound MGMT traffic so that we know the true source of the traffic as opposed to the masqueraded IP address.  On networks we own (LAN,DMZ,MGMT), it's a good idea to route between these using a distance vector protocol like RIP or OSPF.
* We are going to configure fw1 and fw-mgmt in such a way that they know of each other's attached networks.  This should be a refresher from NET150 and NET215 however we will be using vyos and not packet tracer.

* On fw01, remove the static route to the Management Network.  Enable RIP on eth2(LAN) and advertise the DMZ Network
* Go to fw01
```
configure
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
delete protocols static route 172.16.200.0/28
commit
save
```
* On fw-mgmt, Enable RIP on eth0(LAN) and advertise the MGMT network
* Go to fw-mgmt
```
configure
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
delete protocols static route 172.16.200.0/28
commit
save
```

## What does NAT look like from the Outside?
* Create an ad-hoc web server on rw01 using python3
* GO to rw01
* https://linuxconfig.org/running-a-simple-http-web-server-with-one-terminal-command-and-python
* Open terminal
```
#How to install Python 3 on major Linux distros
sudo apt install python3
#Configure simple web server in Linux step by step instructions
python3 -m http.server --bind 127.0.0.1 9000
#go to chrome and type 127.0.0.1:9000 in chrome
^C 
```
Go to rw01
```
mkdir web-test
cd web-test
pwd
echo $(hostname) > index.html
ip a
python3 -m http.server
```
Go to wks01
* open chrome, type 10.0.17.17:8000 in chrome

Deliverable 1.  Show the NATed source IP Address (it should be eth0 on fw01).  In a screenshot similar to the one below.
* screenshot of python3 -m http.server command from above in rw01

* 💡NAT is useful in that it hides internal and often private IP address space from the outside world.  This advantage can be a disadvantage on networks you monitor if it prevents you from easily discovering the true source IP address.

## What does RIP look like on the inside
* On web01, remove the default test page configuration, add a simple index.html file.  On mgmt01, issue a curl to web01 and observe the followed access log on web01.  
* Got web01, log in to root
```
cd /var/log/httpd
rm /etc/httpd/conf.d/welcome.conf
y
echo $(hostname) > /var/www/html/index.html
cat /var/www/html/index.html
pwd
sudo systemctl restart httpd
tail -f access_log
```
Deliverable 2. Provide a screenshot of both your curl (1) as well as the true source IP of mgmt01 as shown in the httpd access log (2)
* Go to mgmt01
* open powershell
```
curl http://172.16.50.3
```

## Tweaking NAT on fw01
* Although we've eliminated NAT on fw-mgmt, Management systems will get to the WAN via the LAN (which does indeed traverses NAT).  We need to add another rule to handle the NAT source address of 172.16.200.0/28, It should look like this.
* go to fw01
```
configure
set nat source rule 20 description "NAT FROM MGMT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.200.0/28
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20
```

Deliverable 3.  repeat the process of creating a python adhoc web server on rw01 and from mgmt01, issue a curl to rw01.  Provide a screenshot similar to the one below that shows the python web server (1) running, the successful curl from mgmt01 (2) and the NAT'd IP address of mgmt01 provided by fw01 as displayed in the python web server console log (3).
* Go to rw01
```
cd web-test
python3 -m http.server
```
* Go to mgmt01
* open powershell
```
hostname
curl http://10.0.17.17:8000
```