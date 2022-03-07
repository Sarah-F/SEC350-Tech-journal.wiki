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
