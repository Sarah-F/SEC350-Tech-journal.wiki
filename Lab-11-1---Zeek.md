# Lab 11.1 - Zeek

* 💡Your company wants to be able to monitor the network traffic that goes into the DMZ and detect threats. Therefore, they assigned you the task of installing and configuring Zeek to be used for network monitoring and threat hunting.
* In this lab we will be using the Zeek (Bro) version that could be installed from the package manager and that is why it will be a couple of versions older than the latest release of Zeek. Please note that the name Zeek and Bro will be used interchangeably.

## Prerequisites and. Downloading and Installing Zeek

* on zeek box
* * change network adapter 1 to DMZ
* * change network adapter 2 to MGMT
* * set user and hostname
```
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
      eth192:
        dhcp4: no
        addresses: [172.16.200.13/28]
    version: 2
^x,y
```
* * Make sure that your zeek system is able to reach the Internet, this would involve a DMZ-to-WAN rule for zeek that is wide open, you can disable it later.
* * on edge
```
configure
show firewall name DMZ-to-WAN rule 60
set firewall name DMZ-to-WAN rule 60 action accept
set firewall name DMZ-to-WAN rule 60 description "allow zeek to connect to the web"
set firewall name DMZ-to-WAN rule 60 source address 172.16.50.3
commit
save
```

