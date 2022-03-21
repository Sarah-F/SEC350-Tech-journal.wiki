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