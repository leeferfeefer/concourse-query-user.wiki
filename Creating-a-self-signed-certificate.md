
## 1. Create private key
`openssl genrsa -des3 -out server.key 1024`  

## 2. Create CSR
`openssl req -new -key server.key -out server.csr`  
**Note:** For _Common Name_, you can put localhost
## 

## 3. Remove key password
`cp server.key server.key.org`  
`openssl rsa -in server.key.org -out server.key`  

## 4. Create certificate
`openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt -sha256 -extfile v3.ext`  
**Note:** For v3.ext, make a file that looks like:

```
authorityKeyIdentifier=keyid,issuer  
basicConstraints=CA:FALSE  
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment   
subjectAltName = @alt_names  
    
[alt_names]   
DNS.1 = localhost
```    


**Note:** This guide was created by referring to: https://www.akadia.com/services/ssh_test_certificate.html