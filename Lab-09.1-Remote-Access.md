# Lab 9.1 Remote Access
* We've hired a remote systems administrator. This administrator will have access to our most sensitive systems via MGMT01 on the MGMT Segment. We need to ensure that the access method is secure, encrypted and features multiple authentication steps. In this case the authentication will be "what they have" in the form of a private key as well as the domain issued credentials for the remote server, mgmt01. During week 10, we will add a GrayLog dashboard that shows when this account is accessed.

## Install the Windows Wireguard Client on traveler
* on traveler
* https://www.wireguard.com/install/
* * https://download.wireguard.com/windows-client/wireguard-installer.exe
* Open first link to and select first option to download second link, this installs WireGuard
* After WireGuard finished installing create a new Wireguard Tunnel called mgmt-vpn, right click on box under tunnels, select add empty tunnel, name it mgmt-vpn, click activate

## Configure wg0 on edge01
* On edge01, configure a new wireguard interface called wg0.  Here are the commands.  Use your traveler public key in your peer configuration.  You will need to figure out how to get your traveler public key to vyos.  Remember, the public key is not in and of itself sensitive.  The private key should not be revealed and should stay on traveler.
* on edge01
```
configure
set interfaces wireguard wg0 address 10.0.99.1/24
set interfaces wireguard wg0 peer traveler-sarah allowed-ips 10.0.99.100/32
set interfaces wireguard wg0 peer traveler-sarah public-key N+O1J3DiQuXKgjH9N2cnAUJImOmZTIRX/3Wxuij31Tc=
set interfaces wireguard wg0 port 51820
run generate pki wireguard key-pair install interface wg0
commit
save
```
* Note, the run command in the last line.  You can use this from within configure mode to "run" commands in system or runtime mode.

## Complete the wireguard configuration on traveler
* The following screenshot illustrates the wireguard configuration necessary to connect, your peer address will be the eth0 interface of your edge01.  Edit your tunnel configuration.  Make sure that the MGMT Network is in the list of Allowed IPs.
* ON MGMT: To copy the private key made in edge for the next part of the lab, PuTTy into edge, use the command. ```show interfaces wireguard wg0 public-key``` and copy.
* On Traveler
* In the wireguard tab, click edit, type the following under the lines the say interface and private key
```
Address = 10.0.99.100/32

[Peer]
PublicKey = rwFmxrrwF3lYT7B4wyeWH6/NNZIli94lGIArtb+BEU8=
AllowedIPs = 10.0.99.1/32, 172.16.200.0/28
Endpoint = 10.0.17.117:51820
```

## Activate and Ping
* You should be able to activate the tunnel on traveler.  Once you've done so, ping the server end of the wireguard tunnel (10.0.99.1) from traveler's end (10.0.99.100)

## Firewalls
#### VPN-TO-LAN
* Create a firewall for VPN TO LAN communication such that.
* Source Address 10.0.99.100 can initiate a connection to mgm01's IP address over tcp/3389.
* on edge01
```
configure
set firewall name VPN-to-LAN default-action drop
set firewall name VPN-to-LAN enable-default-log
set firewall name VPN-to-LAN rule 10 action accept
set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11
set firewall name VPN-to-LAN rule 10 destination port 3389
set firewall name VPN-to-LAN rule 10 protocol tcp
set firewall name VPN-to-LAN rule 10 source address 10.0.99.100
commit
save
```

#### LAN-TO-VPN
* Create a firewall for LAN TO VPN communication such that established connections are allowed back.
```
configure
set firewall name LAN-to-VPN default-action drop
set firewall name LAN-to-VPN enable-default-log
set firewall name LAN-to-VPN rule 1 action accept
set firewall name LAN-to-VPN rule 1 state established enable
commit
save
```

#### VPN Zone
* Create a zone policy attached to the wg0 interface and relate the two firewalls you've just created to that zone.
```
configure
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
set zone-policy zone VPN interface wg0
commit
save
```

#### FW-MGMT LAN-TO-MGMT
* Augment your existing LAN-TO-MGMT rules that essentially duplicates the VPN-TO-LAN rule.
* Go to fw-mgmt
```
configure
set firewall name LAN-to-MGMT rule 30 action accept
set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 30 destination port 3389
set firewall name LAN-to-MGMT rule 30 protocol tcp 
set firewall name LAN-to-MGMT rule 30 source address 10.0.99.100
commit
save
```

## RDP
* Figure out how to enable RDP on mgmt01, this should be restricted to your administrative named user.
* on mgmt01
1. Go to Server Manager, select Local Server, go to the Remote Desktop property, click on the word 'Disabled'
2. In the System Properties window, go to the Remote section, look for the Remote Desktop section, click 'Allow remote connections to this computer'
3. Click Apply and OK
4. Refresh Server Manager. Remote Desktop should be enabled now.

* RDP to mgmt01 from traveler
* on traveler
* go to search tab, type RDP, type 172.16.200.11
* keep the rdp open but half screen it and open powershell in traveler
```
ipconfig
hostname
ping 10.0.99.1
```
Deliverable 2.  Provide a screenshot that shows a successful wireguard tunneled remote desktop connection from traveler to mgmt01 similar to the one below.
-Take screenshot of RDP window and powershell window side by side