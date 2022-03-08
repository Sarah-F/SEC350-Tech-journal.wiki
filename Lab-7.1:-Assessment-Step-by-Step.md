# Network Adapter Settings
* traveler: change network adapter 1 to WAN
* nginx: change network adapter 1 to DMZ
* DHCP: change network adapter 1 to LAN

# Setup Edge01
* on edge, for edge fw01 setup

* Click edit settings,
* Make sure the network adapters are connected properly.
    * NetAdapter1: WAN
    * NetAdapter2: DMZ
    * NetAdapter3: LAN
* edge01 firewall setup script
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/edgefw01Setup.vbash >> edgefw01Setup.vbash
chmod +x edgefw01Setup.vbash
sg vyattacfg ./edgefw01Setup.vbash
```
* This should work and now the hostname should be back to fw1-sarah

## Firewall rules to manually add to edge01
```
configure
show firewall rule WAN-to-DMZ
set firewall name WAN-to-DMZ rule 1 established allowed back
set firewall name WAN-to-DMZ rule 40 description "Allow WAN to access nginx"
set firewall name WAN-to-DMZ rule 40 destination address 172.16.50.5
set firewall name WAN-to-DMZ rule 40 destination port 80
set firewall name WAN-to-DMZ rule 40 protocol tcp
set firewall name DMZ-to-WAN rule 1 established allowed back
set firewall name WAN-to-LAN rule 1 established allowed back
set firewall name DMZ-to-LAN rule 1 established allowed back
set firewall name DMZ-to-LAN rule 20 source address 172.16.50.4
set firewall name DMZ-to-LAN rule 20 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 20 protocol icmp
commit
save
```


# Setup Nginx vbash
*  on edge, for nginx setup
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginxSetup.vbash >> nginxSetup.vbash
sudo chmod +x nginxSetup.vbash
sg vyattacfg ./nginxSetup.vbash

#use niles script if mine doesn't work again
curl https://raw.githubusercontent.com/nileshkhetrapal/SEC350/main/edge/nginx.vbash >> nginx.vbash
sudo chmod +x nginx.vbash
sg vyattacfg ./nginx.vbash

```

# Setup Nginx
* on nginx

```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginx.bash >> nginx.bash
sudo chmod +x nginx.bash
sudo ./nginx.bash
```
* shit didn't work

```
sudo nano /etc/netplan/00-installer-config/yaml
#put correct info inside, will be found in the nginx.bash script
sudo hostnamectl set-hostname nginx01-sarah
sudo useradd sarah-adm
sudo passwd sarah-adm
sudo usermod -aG sudo sarah-adm
sudo nano /etc/rsyslog.d/sec350.conf
     auth,authpriv.*@172.16.200.10:1514;RYSYLOG_SyslogProtocol23Format
^x,y


sudo systemctl restart rsyslog
sudo apt install nginx -Y
ufw allow 'Nginx HTTP'
ufw disable
ufw enable
systemtctl restart nginx
```

* Change /etc/hosts as well to reflect the new hostname
```
sudo nano /etc/hosts
#change first two lines to look line stuff in cat output below
cat /etc/hosts
#output should equal
127.0.0.1 localhost
127.0.1.1 nginx01-sarah
```

dhcp
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/dhcp.bash >> dhcp.bash
sudo chmod +x dhcp.bash
sudo ./dhcp.bash
```

# on edge, traveler
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/travelerFWRules.bash >> travelerFWRules.bash
chmod +x travelerFWRules.bash
sudo ./travelerFWRules.bash
```
* on traveler
* created user, named user, edited IPv4 ethernet settings, renamed the pc https://github.com/Sarah-F/SEC350-Tech-journal/wiki/Lab-3.2-Segmentation-1 
* port forwarding and passswordless ssh
```
#on edge
configure
show nat source
set nat destination rule 30 description "Port Forwarding: HTTP->nginx"
set nat destination rule 30 destination port 80
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol tcp
set nat destination rule 30 translation address 172.16.50.5
set nat destination rule 30 translation port 80
commit
save
```



show service, 
on dns: add ,200
show nat destination
must be on nginx and ssh to jump

i am missing dmz to wan

delete zone-policy, did this but. saved code, reenter the code. after shits fixed, commited. but didnt save
#########put this back on
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone WAN interface 'eth0'
