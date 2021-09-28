# General Notes
There was not much this week in terms of new commands, mostly today we did work with squid using prebuilt config files, and looking through Splunk.  

## Set proxy server in windows:
In order to set our windows host to go through our proxy:  
Open windows settings and click Network then proxy and configure based on the environment like seen below.  
![](https://i.imgur.com/Pdety7U.png)


## Set proxy server for YUM on centos
Edit `/etc/yum.conf` and add the following line:  
`proxy=http://{proxy ip}:{proxy port}`  

then edit `/etc/yum.repos.d/CentOS-Base.repo`  
and comment out all `mirrorlist` lines and uncomment all `baseurl` lines.  

EX:  
![](https://i.imgur.com/pM2atDL.png)

