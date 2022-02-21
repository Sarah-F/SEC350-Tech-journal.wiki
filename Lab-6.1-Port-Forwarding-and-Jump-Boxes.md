# Lab 6.1 Port Forwarding and Jump Boxes

* 💣rw01 has a bit too much information about our internal DMZ network.  Specifically, rw01 knows the internal routing for our DMZ and used this information to create a static route from SEC350-WAN to the DMZ.  A better alternative is to mask the presence of the DMZ altogether with NAT destination rules.

## Remove your static route from rw01
* Deliverable 1.  Provide a screenshot from rw01 similar to the one below that no longer shows the route to the DMZ network.
* on rw01, open terminal
```
sudo ip route show
sudo ip route del 172.16.50.0/29 via 10.0.17.117 dev ens160
ip route
sudo ip route show (or just ip route)
```
* Take a screenshot of the sudo ip route show command output

## Port Forwarding
* We've worked with NAT source rules when dealing with traffic from inside the network going out to the WAN.  Now we are going to add a NAT destination rule (a.k.a. port forwarding) so that any port 80 traffic coming to our firewall's WAN/eth0 interface will be forwarded on to web01. 
* * The destination port refers to the port received by eth0 on fw1
* * The inbound interface is eth0/WAN
* * The address received is "translated" and forwarded to web01 port 80
* on fw01
```
configure
show nat source
set nat destination rule 10 description "HTTP->WEB01"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
commit
save
```

Deliverable 2.  Provide a screenshot similar to the one below that shows a curl to your fw01's eth0 interface's IP address.
* on rw01, in terminal
```
curl http://10.0.17.117
```