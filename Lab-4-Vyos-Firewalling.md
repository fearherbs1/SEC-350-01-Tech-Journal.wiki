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

# Vyos Firewall Commands:

## Zone Setup commands:
Declare a zone and add it to an interface:    
`set zone-policy zone {zone name} interface {interface}`    

Apply a firewall between 2 zones (note the FROM!):  
`set zone-policy zone {zone1} from {zone2} firewall name {firewall name}`  

## Firewall Setup Commands:
Create a firewall and give it a default drop rule:  
`set firewall name {firewall name} default action drop`  

Enable logging to syslog for the firewall:  
`set firewall name {firewall name} enable-default-log`  

## Firewall Rule commands

Create a rule for a firewall:  
`set firewall name {firewall name} rule {rule number} {rule details}`

### rule details 
**These are used in combination with the command above!**  

Accept traffic: `action accept`    
Set a destination address: `destination address {IP Address}`  
Set a destination Port: `destination port {port number}`    
Set a destination Protocol ex. (tcp, udp, icmp): `protocol {protocol}`  
allow established connections to communicate: `state established enable`  

## Show Commands

Show zone config: `show zone`   
Show firewall config: `show firewall name {firewall name}`    


## logging:
vyos stores firewall logs in: 
`/var/log/messages`  

# HW 4 Port Forwarding:
Here are some example commands for port forwarding.  
We are forwarding port 80 to our web01 server in this example:  
```
set nat destination rule 10 description 'Port Forward: HTTP to web01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
```



