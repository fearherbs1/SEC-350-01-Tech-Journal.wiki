# Jump box Info:
```
Section 01:
Internal (default ports):
SSH: 10.0.17.3
Web: http://10.0.17.3/sec350/
External: 
SSH (port = 2222): 192.168.4.31
Web: http://192.168.4.31:8080/sec350/
```

# vyos 

Set external syslog:  
`set system syslog host [ipaddress] facility [syslog facility ie. authpriv] level info`  

don't forget to `commit` and `save`


# Splunk
start splunk:  
while in the splunk folder:  
`/opt/splunk/bin`  

Start Splunk for first time:  
`./splunk start --accept-license`  

Enable Splunk to start on boot:  
`./splunk enable boot-start`  

WebUI port:  
`8000`  


# Rsyslog Config  
```
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}
```