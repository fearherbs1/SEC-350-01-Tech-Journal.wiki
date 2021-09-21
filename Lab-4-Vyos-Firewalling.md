This week we did a bunch of work with the vyos firewall and creating rules.  

# Vyos basic Firewall Steps:

1.) Set up Your Zones and apply them to your interfaces, **This will block networking across the interfaces**  
For this example we will have 2 interfaces, on WAN one LAN:  
`set zone-policy zone LAN interface eth0`  
`set zone-policy zone MGMNT interface eth1`  

2.) Create our LAN-to-WAN firewall, add a default drop rule, and and enable logging.  
`set firewall name LAN-to-MGMNT default action drop`  
`set firewall name LAN-to-MGMNT enable-default-log` 
 

