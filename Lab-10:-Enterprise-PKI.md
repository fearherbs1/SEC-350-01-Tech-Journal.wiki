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

First we also need a copy of our CA's public key get this by doing the following:
`cd /etc/pki/CA/` 
`openssl x509 -in cacart.pem -out /home/{user}/cacert.pub`   









