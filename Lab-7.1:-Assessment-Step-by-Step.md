# Setup Edge01
* on edge, for edge fw01 setup

* Click edit settings,
* Make sure the network adapters are connected properly.
    * NetAdapter1:WAN
    * NetAdapter2: DMZ
    * NetAdapter3: LAN
* edge01 firewall setup script
```
wget https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/edgefw01Setup.vbash
chmod +x edgefw01Setup.vbash
sg vyattacfg edgefw01Setup.vbash
```
* This should work and now the hostname should be back to fw1-sarah


# Setup Nginx vbash
*  on edge, for nginx setup
```
wget https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginxSetup.vbash
sudo chmod +x nginxSetup.vbash
sg vyattacfg nginxSetup.vbash

```

# Setup Nginx
* on nginx
```
wget https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/nginx.bash
sudo chmod +x nginx.bash
```
```
nano /etc/cloud/cloud.cfg
    #change preserve_hostname to true
```
* Change /etc/hosts as well to reflect the new hostname
```
cat /etc/hosts
#output should equal
127.0.0.1 localhost
127.0.1.1 nginx01-sarah
```

dhcp
```
wget https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/dhcp.bash
sudo chmod +x dhcp.bash
```






# on edge, traveler
```
wget https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/travelerFWRules.bash
chmod +x travelerFWRules.vbash
sg vyattacfg travelerFWRules.vbash

```
