# on edge, for edge fw01 setup
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/edgefw01Setup.vbash
chmod +x edgefw01Setup.vbash
sg vyattacfg edgefw01Setup.vbash
```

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

# on edge, for nginx setup
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/nginxSetup.vbash
sudo chmod +x nginxSetup.vbash
sg vyattacfg nginxSetup.vbash

```

# on nginx
open jump-SEC350-01
```
ls /etc/netplan
sudo cat /etc/netplan/00-installer-config.yaml
sudo nano /etc/netplan/00-installer-config.yaml
  change text inside nano to...
  network:
    version: 2
    renderer: networkd
    ethernets:
       ens160:
          dhcp4: false
          addresses: [172.16.50.4/29]
          gateway4: 172.16.50.2
          nameservers: 
            addresses: [172.16.50.2]
^x, y
sudo netplan apply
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
* Create hostname and create named admin user
```
sudo hostnamectl set-hostname nginx01-sarah
sudo useradd sarah-adm
sudo usermod -aG sudo sarah-adm
sudo usermod -aG adm sarah-adm
```
* Step 1 - Installing Nginx, Step 2 – Adjusting the Firewall: We only need traffic on port 80, so HTTP will be fine for this. At this point, the firewall will most likely not be up and running. Enable this and check. Step 3 – Checking your Web Server

```
sudo apt update
sudo apt install nginx -Y
sudo ufw app list
sudo ufw allow 'Nginx HTTP'
sudo ufw status
sudo ufw enable
sudo ufw status
sudo systemctl status nginx
sudo nano /var/www/html/index.html
sudo systemctl restart nginx
```
* Your server should be active and running.
* On mgmt, open chrome and type 172.16.50.2 in the search engine, the words nginx01-sarah should be displayed on the screen







# on nginx
```
#wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/nginx.bash
#sudo chmod +x nginx.bash
```

# on edge, traveler
```
wget https://github.com/Sarah-F/SEC350-Tech-journal/blob/main/AssesmentScripts/travelerFWRules.bash
chmod +x travelerFWRules.vbash
sg vyattacfg travelerFWRules.vbash

```