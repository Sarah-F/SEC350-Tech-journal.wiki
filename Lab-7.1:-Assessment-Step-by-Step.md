# Setup Edge01
* on edge, for edge fw01 setup

* Click edit settings,
* Make sure the network adapters are connected properly.
    * NetAdapter1:WAN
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
```
shit didn't work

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
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/dhcp.bash >> dhcp.bash
sudo chmod +x dhcp.bash
```

# on edge, traveler
```
curl https://raw.githubusercontent.com/Sarah-F/SEC350-Tech-journal/main/AssessmentScripts/travelerFWRules.bash >> travelerFWRules.bash
chmod +x travelerFWRules.bash
```
