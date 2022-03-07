# Setup Edge01
* on edge, for edge fw01 setup

* Click edit settings,
* Make sure the network adapters are connected properly.
    * NetAdapter1:WAN
    * NetAdapter2: DMZ
    * NetAdapter3: LAN
* edge01 firewall setup script
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/edgefw01Setup.vbash
chmod +x edgefw01Setup.vbash
sg vyattacfg edgefw01Setup.vbash
```
* This should work and now the hostname should be back to fw1-sarah












# on jump box
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/jumpSetup.bash
sudo chmod +x jumpSetup.bash
```
* Create a named admin user
```
sudo useradd sarah-adm
sudo usermod -aG sudo sarah-adm
sudo usermod -aG adm sarah-adm
```

# Setup Nginx vbash
*  on edge, for nginx setup
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/nginxSetup.vbash
sudo chmod +x nginxSetup.vbash
sg vyattacfg nginxSetup.vbash

```

# Setup Nginx
* on nginx
```
#wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/nginx.bash
#sudo chmod +x nginx.bash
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








# on edge, traveler
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/travelerFWRules.bash
chmod +x travelerFWRules.vbash
sg vyattacfg travelerFWRules.vbash

```