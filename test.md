stick to this format # Lab 1.2
1. Verified SSH connections
To connect to the VMs we use ssh (hostname)@(ip-address) and input the password of the VMs
<img width="573" height="534" src="https://github.com/user-attachments/assets/843f4f62-34ac-4fa3-b956-7cf20ee0920a" />

SSH command used to connect to a VM.

<img width="515" height="488" src="https://github.com/user-attachments/assets/952f0d33-7850-4788-9a11-3e211a8c78c0" />

Password prompt during SSH login.

<img width="714" height="768" src="https://github.com/user-attachments/assets/e0389db0-1a52-427f-9e29-39a02f0f2160" />

Successful SSH connection.

<img width="720" height="843" src="https://github.com/user-attachments/assets/7494ae41-817b-44c3-85bb-5802d71468f4" />

Active terminal session on VM.

2. Manually rename VM1

After connecting to the VM, we can check the hostname using hostname.
To rename the hostname we use sudo hostnamectl set-hostname mgmt-a

<img width="581" height="345" src="https://github.com/user-attachments/assets/04133d7b-9ac1-4fe9-b55e-7a74dc1315ca" />

Checking current hostname.

<img width="532" height="155" src="https://github.com/user-attachments/assets/db491515-9ed5-45ec-a1e4-6686dc46b73e" />

Command used to change the hostname.

<img width="545" height="198" src="https://github.com/user-attachments/assets/48eb7185-094d-4b1d-b0fb-0946c7f22bb8" />

Applying the new hostname.

<img width="584" height="148" src="https://github.com/user-attachments/assets/298ee4f8-4e7c-4cb4-9ded-2e5dffd1fe34" />

Verifying the hostname has been updated.

3. Update local hostname resolution by configuring /etc/hosts

Done so we can ping without using the full IP.
Always backup /etc/hosts before editing.

<img width="438" height="294" src="https://github.com/user-attachments/assets/9b7316da-35a8-4e10-b8c3-82ed25fbc784" />

Backing up the hosts file.

<img width="563" height="388" src="https://github.com/user-attachments/assets/d52a9ae5-5ee3-4288-a1f2-aec302e175dd" />

Editing /etc/hosts to map hostname to IP.

4. Script
<img width="436" height="155" src="https://github.com/user-attachments/assets/abf365af-3698-4765-95e2-c97f5f2fa1f1" />

Bash script used for automation.

## QUESTIONS
### 1.1 What is a hostname? Why must it be unique?

Hostname is the name assigned to a VM or computer.
It must be unique within a network so systems can correctly identify and communicate with each other.

### 1.2 What is the difference between Static vs Transient Hostname in Linux systemd?

Static hostname is permanently stored in /etc/hostname and persists after reboot.
Transient hostname is temporary, often assigned by DHCP, and resets after reboot.

### 1.3 Which configuration file stores the system hostname and what command can be used to display the current hostname without any arguments?

The hostname is stored in /etc/hostname.
The command hostname displays the current hostname.

### 1.4 What error message would you see if the SSH service is not running on a target VM? How would you diagnose and resolve it?

Error: ssh: connect to host <IP> port 22: Connection refused

Check status using:
sudo systemctl status ssh

Start or enable SSH:
sudo systemctl start ssh
sudo systemctl enable ssh

Install if missing:
sudo apt install openssh-server

### 1.5 Why is it necessary to update /etc/hosts after updating hostnames? What could break if you skip this step?

It ensures the hostname maps to the correct IP address.
If skipped, hostname resolution may fail and some commands or services may not work.

### 1.7 The script uses -euo pipefail at the top. Explain what each flag does and why it is good practice

-e → Exit if a command fails
-u → Error on unset variables
-o pipefail → Fail if any command in a pipeline fails

This prevents hidden errors and makes scripts more reliable.

### 1.8 What security concern arises from storing a plaintext password in a Bash script? Suggest two alternatives

Plaintext passwords can be read by anyone with file access.

Safer alternatives:

SSH key-based authentication
Using secure environment variables or a secret manager