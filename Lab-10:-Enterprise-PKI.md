# Creating simple CA on Linux
Navigate to `/etc/pki/tls/misc` and use the following command to create a CA:  
`./CA -newca`  
This will generate a new private key and prompt for a password as well as information about the CA.  

# Creating a CSR for a webserver on Linux:
Create Private key:  
`openssl genrsa -aes256 -out {outputfile ending in .key}`  

If needed Remove the password from the Key:  
`openssl rsa -in {.key file from previous step} -out {new .key name}`  



