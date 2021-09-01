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
`suyfirewall-cmd --add-port=80/tcp --permanent`  
Be sure to reload the firewall after or the changes will not take effect!  
`sudo firewall-cmd --reload`


* Setting up httpd/Apache


* Setting up rsyslog



## VYOS

* Configuring interfaces


* NAT


* DNS Forwarding

