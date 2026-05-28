# PART 1 
## Task 1 

### Create OwnCloud db 
<img width="650" height="77" alt="image" src="https://github.com/user-attachments/assets/84ac21ef-9b7c-4729-8565-94183ffd6eae" />

### Create OwnCloud user
<img width="753" height="297" alt="image" src="https://github.com/user-attachments/assets/c181ef47-3549-4e83-b118-064838cf5582" />

### Give permissions
<img width="523" height="70" alt="image" src="https://github.com/user-attachments/assets/a599a27c-07ce-44bc-9afd-5cc9e2be3c22" />

### Verify 
<img width="530" height="141" alt="image" src="https://github.com/user-attachments/assets/dd9d0f33-7923-4515-ae68-7dbf5428f1bb" />

## Task 2
### Editing MariaDb config
<img width="736" height="482" alt="image" src="https://github.com/user-attachments/assets/6f3644d4-8c5d-4a96-8f63-22e83c93c937" />

## Task 3 - Prove App-e can reach db 
### Install MariaDB client if not present
<img width="607" height="195" alt="image" src="https://github.com/user-attachments/assets/702ad116-3747-4203-9741-66ec41e14281" />
<img width="572" height="267" alt="image" src="https://github.com/user-attachments/assets/2881720b-9c76-485e-98e3-9d1bf64456df" />
### Connected 
<img width="671" height="177" alt="image" src="https://github.com/user-attachments/assets/0d4bade3-d9ee-423b-a076-6ebf5492e98c" />

# Part 2
## Install PHP 8.2 and Apache
### Add PHP repo
<img width="481" height="162" alt="image" src="https://github.com/user-attachments/assets/bb4c9d99-fad7-4320-a30f-a572339da9cb" />

## Task 4
### Install PHP 7.4 with all extensions OwnCloud requires
<img width="564" height="221" alt="image" src="https://github.com/user-attachments/assets/c6d01432-31f6-40a7-a518-8c166c2df99d" />

### Set PHP 7.4 as default
* updated the php 7.4
* Disabled PHP 8.3 in Apache if it was enabled
* Enable PHP 7.4 in Apache
<img width="519" height="150" alt="image" src="https://github.com/user-attachments/assets/09c4ce6b-4785-4c90-8f1c-ff2e1a5399c7" />

## Task 5 - Adjust PHP memory, upload, and post limits for OwnCloud
<img width="510" height="102" alt="image" src="https://github.com/user-attachments/assets/4e92b247-8836-4869-aa18-29c5052d5f6c" />

## Task 6: Install Apache and enable required modules
<img width="747" height="362" alt="image" src="https://github.com/user-attachments/assets/6c407688-8689-4205-bc2f-cb60eda77631" />

# Part 3
## Task 7: Add the repository and its signing key
### Add the Repository 
```bash
echo 'deb http://download.opensuse.org/repositories/isv:/ownCloud:/server:/10/
Ubuntu_22.04/ /' \
| sudo tee /etc/apt/sources.list.d/isv:ownCloud:server:10.list
```

### Add the Signing key 
```bash
curl -fsSL https://download.opensuse.org/repositories/isv:ownCloud:server:10/
Ubuntu_22.04/Release.key \
| gpg --dearmor \
| sudo tee /etc/apt/trusted.gpg.d/isv_ownCloud_server_10.gpg > /dev/null
```
<img width="719" height="426" alt="image" src="https://github.com/user-attachments/assets/287200e1-6de3-4a57-a12e-85676217edcc" />

### Install OwnCloud
<img width="1021" height="427" alt="image" src="https://github.com/user-attachments/assets/656cd68a-d7c9-44aa-b6fe-5bc1d28fcd2a" />

## Task 8 - Create the OwnCloud virtual host configuration
<img width="734" height="440" alt="image" src="https://github.com/user-attachments/assets/5606feef-e0ba-4c05-8d56-db9500b24a4b" />

### Enable the virtual host
<img width="394" height="185" alt="image" src="https://github.com/user-attachments/assets/955d1e68-9164-4c2e-a35a-d11527cca9ea" />

## Task 9 -  Ensure the web server owns all OwnCloud files
<img width="478" height="80" alt="image" src="https://github.com/user-attachments/assets/09fa6294-df95-4e0d-85a8-b95f9ca370a5" />

## Task 10 - Open OwnCloud and complete the wizard
<img width="557" height="1356" alt="image" src="https://github.com/user-attachments/assets/2f8dfa5b-4f0c-41ea-ace7-2eb32dda5328" />
<img width="1074" height="399" alt="image" src="https://github.com/user-attachments/assets/66bf8f6a-0f43-45bb-9c30-cdcbfedf57e7" />

## Task 11 -  Check the installation using OwnCloud’s command-line tool
<img width="514" height="146" alt="image" src="https://github.com/user-attachments/assets/351b1e9b-13a6-4f3d-92d9-331e77126179" />

### Set trusted domains 
<img width="630" height="103" alt="image" src="https://github.com/user-attachments/assets/0caaa7f9-a075-4128-86a4-15d8e1e5138b" />
<img width="630" height="103" alt="image" src="https://github.com/user-attachments/assets/0caaa7f9-a075-4128-86a4-15d8e1e5138b" />

## Task 12 - Verify the installation works end-to-end
<img width="674" height="149" alt="image" src="https://github.com/user-attachments/assets/aa7f9a51-f228-4fd1-853c-f7b6d8377f88" />
<img width="674" height="149" alt="image" src="https://github.com/user-attachments/assets/aa7f9a51-f228-4fd1-853c-f7b6d8377f88" />
