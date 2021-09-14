In this lab, we did some basic configuration to set up or enviorment.

## Linux

* Setting hostnames in Linux  

`hostnamectl set-hostname test-hostname01`

* Creating sudo users in Linux
First make your user   
`adduser thomas`  
then give it a password if It does not prompt you to do so already  
`passwd thomas`  
Then add it to the sudo user group depending on the os, for centos the  group is `wheel`  
`usermod -aG wheel thomas`  

* Assigning static IPs in Linux
If using a Linux distro with a gui, enter the distro's settings and set the ipv4 config to manual.  
If using Centos, run the network manager and set the interface to manual by using this command:  
`nmtui`  


* Updating firewall in Linux
In this case we will be using firewalld 
To add a port:  
`firewall-cmd --add-port=80/tcp --permanent`  
Be sure to reload the firewall after or the changes will not take effect!  
`sudo firewall-cmd --reload`


* Setting up httpd/Apache
These instructions apply to centos:  
First install apache:  
`sudo yum update httpd`  
`sudo yum install httpd`  

Then start and enable its service:  
`sudo systemctl enable httpd`  
`sudo systemctl start httpd`  
You can check that it is running by running:  
`sudo systemctl status httpd`  

Don't forget to allow it through the firewall! 



* Setting up rsyslog

Log receiving Machine:  

On you machine open up the syslog config file: 
`sudo vim /etc/rsyslog.conf`  
Then uncomment these lines to enable tpc and udp log gathering:  
`$ModLoad imudp`  
`$UDPServerRun 514`  
`$ModLoad imtcp`  
`$inputTCPServerRun 514`  
restart the syslog service:  
`systemctl restart rsyslog`  

Logging Machine:  
create a config file under `/etc/rsyslog.d/` in this case we will use:  
`/etc/rsyslog.d/sec350.conf`  
add the following line to that file:  
`user.notice @IP_OF_COLLECTION_SERVER_HERE`  

```
the line in sec350.conf means:
user=syslog facility
notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP
IP_OF_COLLECTION_SERVER_HERE=Remote Syslog Server
```  
And lastly, restart Rsyslog:  

`systemctl restart rsyslog` 




## VYOS
* set hostname:  
`set system host-name <hostname>`  

* change password:  
`set system login user [username] authentication plaintext-password [password]`  

* Configuring interfaces
First, remove any dhcp settings if dhcp is not needed:  
`delete interfaces ethernet eth0 address dhcp`  
Then set the IP of the interface replace the IP and mask here with the one you need to use:  
`set interfaces ethernet eth0 address 192.168.1.1/24`  
And be sure to commit and save the changes!!    
`commit`   
`save`    
Check your work with:  
`show interfaces`  

* Static Route:  
`set protocols static route 0.0.0.0/0 next-hop <nexthopaddress>`  

* system name server:  
`set system name-server <dnsserver>`  

* NAT
Configure a standard NAT masquerade rule with the following commands:  
`configure`  

add a description: 
`set nat source rule 10 description “enter description here, ie. nat from x to x”`    

 Set the outbound interface, in this case we used eth0:  
`set nat source rule 10 outbound-interface eth0`   

Set the source network address, here we used 172.16.50.0/29  
`set nat source rule 10 source address 172.16.50.0/29`    

set the translation type:  
`set nat source rule 10 translation address masquerade`    

Don't forget to commit and save!  

* DNS Forwarding
DNS also has to be forwarded as well to allow hostname resolution:  

set the listening address for dns requests:  
`set service dns forwarding listen-address 172.16.50.2`   

Allow those requests from the NATed subnet  
`set service dns forwarding allow-from 172.16.50.0/29`  

Don't forget to commit and save.


