# 3.1 Deploy Puppet Modules for Sudo and MOTD Configuration (Lab 03.1 Duration- 2hrs)

### 1. Verify Environment
Confirm Puppet server is running.
Verify module path using:
sudo puppet config print modulepath
<img width="848" height="272" alt="image" src="https://github.com/user-attachments/assets/b65c2c6c-de46-4b1c-b0f6-b656865670ee" />

### 2. Create sudo Puppet Module
Create the module structure:
sudo mkdir -p $MODPATH/sudo/{manifests,files/etc,templates}
Implement:
- manifests/init.pp
- Manage the sudo package
- Deploy /etc/sudoers using a static file
- Use validate_cmd with visudo
Copy the existing sudoers file:
sudo cp /etc/sudoers $MODPATH/sudo/files/etc/sudoers
<img width="576" height="167" alt="image" src="https://github.com/user-attachments/assets/315d3117-7175-4469-9528-7a6f6d23791b" />
<img width="443" height="314" alt="image" src="https://github.com/user-attachments/assets/ecb5527a-7c63-4c72-ba34-67808a11675e" />
<img width="612" height="97" alt="image" src="https://github.com/user-attachments/assets/af1c8cd5-1348-42d5-9cdc-b0bc5ca201d4" />
<img width="680" height="87" alt="image" src="https://github.com/user-attachments/assets/16d80b21-26c3-46d2-8ece-adb257a33412" />
<img width="583" height="119" alt="image" src="https://github.com/user-attachments/assets/7c3b5690-ca1a-4c76-9d04-b3b06853dd78" />
<img width="744" height="163" alt="image" src="https://github.com/user-attachments/assets/13ddd27b-4c6f-45ce-8745-9f169360157a" />

### 3. Apply Module to db-x
Update site.pp by including  your newly created sudo class
Run the agent on db-x:
Verify:
- Package installed
- /etc/sudoers deployed
- Agent run is idempotent
<img width="561" height="262" alt="image" src="https://github.com/user-attachments/assets/5100ee99-995e-44ae-a695-bc0b9a76f064" />

### 4. Create  and apply motd Template Module
Create module structure:
sudo mkdir -p $MODPATH/motd/{manifests,templates}
Implement:
- templates/motd.epp
- manifests/init.pp
The template must include node-specific values using facts:
- hostname
- IP address
- OS description

<img width="618" height="991" alt="image" src="https://github.com/user-attachments/assets/99aa7d6d-1355-4142-97fd-d6983bb27843" />
<img width="400" height="184" alt="image" src="https://github.com/user-attachments/assets/064d7bfa-dc59-4302-9b92-17dca77fa164" />


### 5. Deploy MOTD Module to All Nodes
Update site.pp so all nodes include the module:
include motd

Run Puppet agent on:
- db-x
- app-x
- backup-x
- mgmt-x
Verify /etc/motd differs per node.
<img width="715" height="282" alt="image" src="https://github.com/user-attachments/assets/bf6e8468-b011-469f-b1ec-fc71eb82ddc5" />
<img width="704" height="255" alt="image" src="https://github.com/user-attachments/assets/b501841f-3e3b-4a79-b513-cde68f9d2985" />
<img width="728" height="246" alt="image" src="https://github.com/user-attachments/assets/aa578e65-11c0-4b56-b9f0-b343ac05b174" />
<img width="943" height="248" alt="image" src="https://github.com/user-attachments/assets/360df9d1-6041-4545-98ba-091063e0275c" />
<img width="907" height="288" alt="image" src="https://github.com/user-attachments/assets/f5971278-233a-41cf-a603-db73af318aab" />

<img width="738" height="267" alt="image" src="https://github.com/user-attachments/assets/4521abbf-4ace-40af-9f4b-09a1fa0f2d1d" />

### 6. Test Desired State Enforcement
On db-x intentionally break the configuration:
sudo chmod 0777 /etc/sudoers
Run the Puppet agent again and confirm Puppet restores the correct permissions.

### 7. Refactor with a Common Class
Create a common module:
class common {
  include sudo
  include motd
}
Update site.pp so nodes include common instead of repeating modules.