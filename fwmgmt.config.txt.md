#show configuration commands | grep -v "syslog\|ntp\|login\|consolw\|config\|hw-id\|loopback\|conntrack"
```
set firewall name LAN-to-MGMT default-action 'drop'
set firewall name LAN-to-MGMT enable-default-log
set firewall name LAN-to-MGMT rule 1 action 'accept'
set firewall name LAN-to-MGMT rule 1 state established 'enable'
set firewall name LAN-to-MGMT rule 10 action 'accept'
set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 10 destination port '1514'
set firewall name LAN-to-MGMT rule 10 protocol 'udp'
set firewall name LAN-to-MGMT rule 15 action 'accept'
set firewall name LAN-to-MGMT rule 15 destination address '172.16.200.10'
set firewall name LAN-to-MGMT rule 15 protocol 'icmp'
set firewall name LAN-to-MGMT rule 20 action 'accept'
set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.11'
set firewall name LAN-to-MGMT rule 20 source address '172.16.150.50-172.16.150.100'
set firewall name MGMT-to-LAN default-action 'drop'
set firewall name MGMT-to-LAN enable-default-log
set firewall name MGMT-to-LAN rule 1 action 'accept'
set interfaces ethernet eth0 address '172.16.150.3/24'
set interfaces ethernet eth0 description 'SEC350-LAN'
set interfaces ethernet eth1 address '172.16.200.2/28'
set interfaces ethernet eth1 description 'SEC350-MGMT'
set nat source
set protocols rip interface eth0
set protocols rip network '172.16.200.0/28'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service ssh listen-address '172.16.200.2'
set service ssh loglevel 'verbose'
set system console device ttyS0 speed '115200'
set system host-name 'fw-mgmt-sarah'
set system name-server '10.0.17.2'
set system name-server '172.16.150.2'
set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'
set zone-policy zone LAN interface 'eth0'
set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'
set zone-policy zone MGMT interface 'eth1'
```