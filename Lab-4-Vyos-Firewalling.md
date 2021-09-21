This week we did a bunch of work with the vyos firewall and creating rules.  

# Vyos basic Firewall Steps:

1.) Set up Your Zones and apply them to your interfaces, **This will block networking across the interfaces**  
For this example we will have 2 interfaces, on WAN one LAN:  
```
set zone-policy zone LAN interface eth0`  
set zone-policy zone MGMNT interface eth1`  
```

2.) Create our WAN-to-LAN firewall, add a default drop rule, enable logging, and assign it to the correct zone      
note that vyos uses `x from x` rather `than x to x`  
```
set firewall name WAN-to-LAN default action drop  
set firewall name WAN-to-LAN enable-default-log 
set zone-policy zone LAN from WAN firewall name WAN-to-LAN 
```
3.) Add your rules to the firewall. In this example, we allow syslog traffic (port 514) to a syslog server on 172.16.200.10:  
```
set firewall name WAN-to-LAN rule 10 action accept
set firewall name WAN-to-LAN rule 10 destination address 172.16.200.10
set firewall name WAN-to-LAN rule 10 destination port 514
set firewall name WAN-to-LAN rule 10 protocol udp
``` 

4.) Allow established connections from wan to communicate back to the LAN:
```
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable
```
5.) setup our LAN-to-WAN firewall, add add default drop rule and enable logging:
```
set firewall name LAN-to-WAN default action drop  
set firewall name LAN-to-WAN enable-default-log 
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
```

6.) As this is our LAN-to-WAN firewall we are going to allow all traffic out using this rule: 
```
set firewall name LAN-to-WAN rule 1 action accept
```
