# Refers to: https://request.op-bit.nz/Ticket/Display.html?id=100
OwnCloud was serving content over HTTP. This meant that attackers could potentially intercept usernames, passwords and file transfers. To improve security and comply with industry best practices, SSL/TLS encryption was implemented using Let's Encrypt certificates.

## Step 1: Before Implementing, Owncloud was assessed using :
http://owncloud-e.op-bit.nz
and the browser displayed [Not secure warning]:
<img width="612" height="33" alt="image" src="https://github.com/user-attachments/assets/1107ff9f-a8da-4d0d-8296-cbeee3cec7f5" />

## Step 2: Install Certbot:
To obtain a trusted SSL certificate, Certbot was installed using Snap.

* First verify snap:
<img width="231" height="122" alt="image" src="https://github.com/user-attachments/assets/537566f2-139b-43d1-8efe-48eb42d4e0fd" />

* Install CertBot:
<img width="439" height="74" alt="image" src="https://github.com/user-attachments/assets/cbc0cda5-6857-44b2-bb8e-0431624fbaf0" />

* Verify CertBot was installed :
<img width="243" height="47" alt="image" src="https://github.com/user-attachments/assets/68e72aec-7da2-42d3-b94d-dc3de3ae4cea" />

* Verify that the CertBot can be run using the command:
<img width="440" height="36" alt="image" src="https://github.com/user-attachments/assets/f8f7ac89-c9d9-415e-9f6a-bd9de53868e8" />

## Step 3: Request SSL Certificate:
* Run Certbot with Apache integration:
<img width="828" height="299" alt="image" src="https://github.com/user-attachments/assets/3cd98200-11ea-4991-8bf3-a5491fa299e0" />

* Certificate Information
<img width="623" height="302" alt="image" src="https://github.com/user-attachments/assets/0c901693-b654-45e0-9255-62b21c524503" />

* To make sure the certificate renews run :
<img width="633" height="193" alt="image" src="https://github.com/user-attachments/assets/1762bcf9-78b4-43e5-b255-f61f401a343f" />

* To verify it was moved to https:
<img width="508" height="113" alt="image" src="https://github.com/user-attachments/assets/65558905-9054-4f16-a278-06cc5f6c8971" />

* To verify the SSL:
<img width="555" height="171" alt="image" src="https://github.com/user-attachments/assets/848ed1f1-71e8-4c93-adbd-a6e8d683eb6f" />

## Step 4 Enable HSTS Header:
To improve security and prevent downgrade attacks, the HTTP Strict Transport Security (HSTS) header was enabled in the Apache SSL configuration.

`` 
Strict-Transport-Security: max-age=31536000; includeSubDomains
``

<img width="671" height="485" alt="image" src="https://github.com/user-attachments/assets/146ea5e1-d8b0-4fc8-bdab-9fdebe7b7b4c" />

And was confirmed in:

<img width="500" height="189" alt="image" src="https://github.com/user-attachments/assets/076d05ce-3581-4d28-9b1f-965cf3fe9ac9" />

* Verifying the connection with openssl s_client -connect yourserver:443:

<img width="559" height="186" alt="image" src="https://github.com/user-attachments/assets/6f6dac9a-b5cb-4a81-bc97-7aa9b76633db" />

* As you can see the browser uses HTTPS and there is no issues:

<img width="886" height="505" alt="image" src="https://github.com/user-attachments/assets/c7ba68f0-9e38-4b7a-bd1c-9ef2aab0b579" />

## STEP 5 Disable TLS 1.0 and 1.1 :

Before doing it the SSL protocol was:

<img width="571" height="34" alt="image" src="https://github.com/user-attachments/assets/3d0ed08a-c9f0-4d75-9292-1afc395f4f28" />

<img width="660" height="782" alt="image" src="https://github.com/user-attachments/assets/462c2ec5-b8a8-40d4-a92c-13c0e7cc88ab" />

 And Now it has been changed to :

<img width="525" height="42" alt="image" src="https://github.com/user-attachments/assets/6ce17d7f-902b-47c4-8d46-dc1a70b87033" />

* Testing that if it has been completely diabled:

<img width="929" height="706" alt="image" src="https://github.com/user-attachments/assets/3d62651f-6fce-4e57-a0ef-f30288cd8944" />
