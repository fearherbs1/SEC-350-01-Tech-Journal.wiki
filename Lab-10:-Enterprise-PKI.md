# Creating simple CA on Linux
Navigate to `/etc/pki/tls/misc` and use the following command to create a CA:  
`./CA -newca`  
This will generate a new private key and prompt for a password as well as information about the CA.  

# Creating a CSR for a webserver on Linux:
Create Private key:  
`openssl genrsa -aes256 -out {outputfile ending in .key}`  

If needed Remove the password from the Key:  
`openssl rsa -in {.key file from previous step} -out {new .key name}`  

Now we can create a CSR using this key:  
`openssl req -new -key {.key file} -out {.csr output file}`  

# Signing The CSR into a certificate on the CA:
First transfer the CSR to the CA below is a quick example using SCP from the webserver:  
`sudo scp {.csr file} {username}@{ip of CA}:`  

Move the file to the `/etc/pki/CA/newcerts/` folder:   
`sudo mv {.csr file} /etc/pki/CA/newcerts/`  

Now we can sign the CSR:  
`openssl ca -in {.csr file} -out {output file ending in .cert}`  

We now have a signed certificate!

# Convert cert to x509 for use in a webserver:
use the following openssl command to convert our cert:   
`openssl x509 -in {.cert file} -out {converted output file .cert}`    


# Send and install on the webserver:

First, we also need a copy of our CA's public key get this by doing the following:  
`cd /etc/pki/CA/`     
`openssl x509 -in cacart.pem -out /home/{user}/cacert.pub`     

Transfer both the signed cert and .pub file to the webserver using SCP.   

Install modssl for apache:  
`yum install mod_ssl`  

Make a folder for all of our cert files, move them all in and change SELinux file types:  

`sudo cp cacert.pub {.cert file} {webserver .key file} /etc/httpd/ssl`  
`sudo chown -R root:apache /etc/httpd/ssl`  
`sudo chmod 640 /etc/httpd/ssl/*`  
`sudo restorecon -R /etc/httpd`  

Verify that the files have the `http_config_t` atribure using the following command:  
`sudo ls -lZ /etc/httpd/ssl`  

Edit /etc/httpd/conf.d/ssl.conf and add in your private key, cert, and CA public key:  
`SSLCertificateFile /etc/httpd/ssl/{.cert file}`  
`SSLCertificateKeyFile /etc/httpd/ssl/{.key file}`  
`SSLCertificateChainFile /etc/httpd/ssl/{ca .pub file}`  

Then allow SSL through the firewall, reload the firewall and then restart httpd:   
`sudo firewall-cmd --add-port=443/tcp --permanent`  
`sudo firewall-cmd --reload`  
`sudo systemctl restart httpd`  

# Import the CA .pub on windows:
Open cert manager:  
![](https://i.imgur.com/MqeyFbg.png)  

Then import the cert under `Trusted Root Certification Authorities`:   

![](https://i.imgur.com/IfFs9fP.png)  


# A note on hostnames:

In order for the cert to not give an error when browsing to the webserver the hostname needs to be used to connect to it. This can be done with the hosts file on windows as seen below but should be done using a DNS server:  

Add an entry to the following file (note: admin notepad is needed):    
`C:\Windows\System32\drivers\etc\hosts`    

The entry format looks like this:  

`1.1.1.1  example-hostname`    





