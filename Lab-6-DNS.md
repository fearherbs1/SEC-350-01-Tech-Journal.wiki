In this lab we incorporated DNS into our environment.  

# Vyos Commands:

## DNS forwarding based on destination domain:  
This command allows DNS resolution requests for specific domains to forward to a different DNS server.

`set service dns forwarding domain {domain} server {dns server IP}`  

# Notes:
You need to allow DNS through the Vyos firewall! (just like anything else)  

Hitting `?` while in the vyos command line will give you all of the possible next options for the command.  