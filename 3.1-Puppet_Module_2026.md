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
<img width="566" height="69" alt="image" src="https://github.com/user-attachments/assets/449de274-0d83-4295-b541-18bcd6b055bc" />
<img width="617" height="379" alt="image" src="https://github.com/user-attachments/assets/aaa45eb1-2908-4fec-a0fc-500c9f984a62" />
<img width="564" height="273" alt="image" src="https://github.com/user-attachments/assets/257c6e22-3a80-4796-886d-4717e7e3e0c9" />
<img width="433" height="200" alt="image" src="https://github.com/user-attachments/assets/41566db5-c96a-4291-9b8b-884fdf1ba461" />

<img width="738" height="267" alt="image" src="https://github.com/user-attachments/assets/4521abbf-4ace-40af-9f4b-09a1fa0f2d1d" />

### 6. Test Desired State Enforcement
On db-x intentionally break the configuration:
sudo chmod 0777 /etc/sudoers
Run the Puppet agent again and confirm Puppet restores the correct permissions.
<img width="395" height="89" alt="image" src="https://github.com/user-attachments/assets/77715f0c-ddc9-42d8-adcd-c866eb70bb72" />
<img width="503" height="181" alt="image" src="https://github.com/user-attachments/assets/31472e7f-303c-470e-87c0-e6c6fd13133f" />
<img width="556" height="187" alt="image" src="https://github.com/user-attachments/assets/be7da062-27b7-45f4-b442-871a28957bd7" />
<img width="721" height="388" alt="image" src="https://github.com/user-attachments/assets/ca357cd3-ed7a-47bb-9a24-7e6a6ea9d744" />
<img width="430" height="85" alt="image" src="https://github.com/user-attachments/assets/5bc65d72-67d7-444e-a410-b5395f664331" />

### 7. Refactor with a Common Class
Create a common module:

<img width="766" height="94" alt="image" src="https://github.com/user-attachments/assets/374b5223-018d-4a96-9465-8ffb0d659bff" />

Update site.pp so nodes include common instead of repeating modules.

<img width="336" height="307" alt="image" src="https://github.com/user-attachments/assets/2825a473-f87e-4532-992b-9061ad13efae" />

-Running agent again to confirm
<img width="561" height="257" alt="image" src="https://github.com/user-attachments/assets/12fba2fc-6af7-475e-aca8-d242df2e5fe5" />
-Class common must be created in this directory:
<img width="616" height="20" alt="image" src="https://github.com/user-attachments/assets/729a85d7-45e7-4e8f-b236-6ccbdaa9071d" />
### If you needed to add a new module (e.g., include ntp) to every node, how many files do you edit with the refactored structure vs the original?
Originally to add new modules e.g (include ntp) we would have to edit all nodes (4) now we only have to edit one file (/modules/common/manifests/init.pp) and include in the common class
### What is the purpose of node default in site.pp? When does a node match it?
The node default block is a fallback.
Puppet uses it only if a node does not match any other named node definition.

### What is the risk of automatically applying the default node block to every unknown node? How to mitigate it in production?

Risk:
Unknown or unauthorized nodes could automatically receive configuration intended only for approved nodes, creating security and stability problems.
Mitigation:
Disable autosigning, require manual certificate approval, or avoid applying the default node configuration automatically by keeping node default minimal or empty.