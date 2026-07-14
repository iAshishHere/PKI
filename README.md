# PKI Use Cases and examples

## Use Case 1. 
### A quick experiment to generate a private & public key using openssl, encrypt something and then decrypt it using the public key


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

##  How it is used in real life 

```
Whenever you visit a legit website, let's take any banking site, as soon as your browser makes a TLS connection with that website, the website will send a certificate to the client (brwoser in this case), and browser will verify the certificate. Then on wards, anything you send to the banking website, it will be automatically be encrypted by the browser using the public key it recieved as a part of certificate, and the server (banking website) will decrypt it using the private key. Same as our exmaple.

Certificate includes : 
> Owner: banking-site
> Public key
> signed by: DigiCert / etc.
> Expires: 
```




## Use Case 2. 
### How to sign a certificate using private key and verify it using public key

Follow the same process to create private and public keys and secret.txt

####  Sign it using the private key
```
openssl dgst -sha256 -sign private.key -out sign_secret.txt secret.txt
```

####  Verify it using the public key
```
openssl dgst -sha256 -verify public.pem -signature sign_secret.txt secret.txt
```

####  If it was the correct public or private key, it should be verified
```
Verified OK
```

##  How it is used in real life 

```
Remember with the above example on how the certificate gets exchange during the TLS handshake? Which allows the browser to securly use public key to encrypt and private to decrypt. This was over simplified for the explanation.

What if instead of the bank website, someone else has sent the certificate, how would your browser actually verifies it? 

So the server proves it owns the private key by signing the TLS handshake, which then client (browser) verifies it using the same public key. This is how browser verifies the sender was legit. 
Once successfully verified, both the parties shares AES session (Advance Encryption Standard) key and all subsequent data is encrypted with AES, not the with server's RSA public key. It was only for the identity. 

Data exchange will happen using AES key (from TLS 1.3, in TLS 1.3, it was withg RSA keys)

```



##  How AES session key is generated?

```
It uses Ephemeral Diffle-Hellman (ECDHE)
Both the parties agrees on public numbers, as an example:
prime (p) = 23
generator (g) = 5
Even attacker can know this number during exchange

Now browser choose a secret let say a = 6 (no body knows this except browser)
Browser will compute it : 
A = g power a mod p => 5 power 6 mod 23 = 8

Browser sends 8 

Server does the same:
b=15
B = 5 power 15 mode 23 = 19

The server sends 19

Attacker can only see: 
p 23
g 4
A 8
B 19

What they don't see
a=6
b=15

Now browser computes the shared secret
its own original secret a=6
servers public value B=19
It computes B power a mode 23
    19 power 6 mod 23 = 2


Same thing is done by the server, 
original secret b=15
browser public value  A=8
It computes A power b mode 23
    8 power 15 mod 23 = 2

Shared secret value is 2, even hacker can't do anything just by knowing this value
This shared secret is turned into AES session key
```

Therefore, RSA supports two operation:<br>
1. Encryption 
2. Signature 

In above example, we understood both of them. 




## Kubernetes PKI



## SAML, OAuth2.0 and Open ID Connect or OIDC

## Implement SSO in Azure using Microsoft Entra ID

## Federated credential in Azure (also known as Workload Identity Federation)

