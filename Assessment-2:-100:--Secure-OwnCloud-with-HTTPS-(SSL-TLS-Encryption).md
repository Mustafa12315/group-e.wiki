OwnCloud was serving content over HTTP. This meant that attackers could potentially intercept usernames, passwords and file transfers. To improve security and comply with industry best practices, SSL/TLS encryption was implemented using Let's Encrypt certificates.

## Step 1: Before Implementing, Owncloud was assessed using :
http://owncloud-e.op-bit.nz
and the browser displayed [Not secure warning]:
<img width="612" height="33" alt="image" src="https://github.com/user-attachments/assets/1107ff9f-a8da-4d0d-8296-cbeee3cec7f5" />

## Step 2: Install Cetbot:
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
Run Certbot with Apache integeration:
<img width="845" height="319" alt="image" src="https://github.com/user-attachments/assets/7e1afba9-9bc9-4b10-ac4b-ba8e0bc24930" />
