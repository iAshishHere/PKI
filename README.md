# PKI

## 1. A quick experiment to generate a private & public key using openssl, encrypt something and then decrypt it using the public key


####  Generate a private key
```
openssl genpkey -algorithm RSA -out private.key
```
OR
```
openssl genpkey -algorithm RSA -out private.key -pkeyopt rsa_keygen_bits:2048
```

####  Generate a public key
```
openssl rsa -pubout -in private.key -out public.pem
```

####  Create a file which we will encrypt and decrypt 
```
echo "Ashish" >> secret.txt
```

####  Encrypt it using public key
```
openssl pkeyutl -encrypt -pubin -intake public.pem -in secret.txt -out encrypt-secret.txt
```

##### This will generate a encrypted file encrypt-secret.txt with no meaning and cannot be understood by humans until it is decrypted 

####  Decrypt it using private key
```
openssl pkeyutl -decrypt -intake private.key -in encrypt-secret.txt -out decrypt-secret.txt
```


####  verify 
```
cat decrypt-secret.txt
```

####  output 
```
Ashish
```