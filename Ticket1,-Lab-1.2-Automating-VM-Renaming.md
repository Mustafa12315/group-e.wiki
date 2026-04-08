# # **Lab 1.2**

### Refers to Ticket #10: https://request.op-bit.nz/Ticket/Display.html?id=5
1. Verified SSH connections:
* To connect to the VMs we use the ssh (hostname)@(ip-address) and input the password of the VMs

<img width="573" height="534" alt="image" src="https://github.com/user-attachments/assets/843f4f62-34ac-4fa3-b956-7cf20ee0920a" />
<img width="515" height="488" alt="image" src="https://github.com/user-attachments/assets/952f0d33-7850-4788-9a11-3e211a8c78c0" />
<img width="714" height="768" alt="image" src="https://github.com/user-attachments/assets/e0389db0-1a52-427f-9e29-39a02f0f2160" />
<img width="720" height="843" alt="image" src="https://github.com/user-attachments/assets/7494ae41-817b-44c3-85bb-5802d71468f4" />

2. Manually rename VM1 to understand the hostname configuration process:
* After connecting to the VM, we cacn check the hostname of the VM using the "hostname", As shown below.
* And to rename the hostname we use " sudo hostnamectl set-hostname mgmt-a"
<img width="581" height="345" alt="image" src="https://github.com/user-attachments/assets/04133d7b-9ac1-4fe9-b55e-7a74dc1315ca" />
<img width="532" height="155" alt="image" src="https://github.com/user-attachments/assets/db491515-9ed5-45ec-a1e4-6686dc46b73e" />
<img width="545" height="198" alt="image" src="https://github.com/user-attachments/assets/48eb7185-094d-4b1d-b0fb-0946c7f22bb8" />
<img width="584" height="148" alt="image" src="https://github.com/user-attachments/assets/298ee4f8-4e7c-4cb4-9ded-2e5dffd1fe34" />

3.Update local hostname resolution by configuring /etc/hosts.
* Done so we can ping without using entire IP
* Always backup /etc/hosts file
<img width="438" height="294" alt="image" src="https://github.com/user-attachments/assets/9b7316da-35a8-4e10-b8c3-82ed25fbc784" />
<img width="563" height="388" alt="image" src="https://github.com/user-attachments/assets/d52a9ae5-5ee3-4288-a1f2-aec302e175dd" />

4.Script

<img width="436" height="155" alt="image" src="https://github.com/user-attachments/assets/abf365af-3698-4765-95e2-c97f5f2fa1f1" />

# # QUESTIONS
1.1 What is a hostname? Why must it be unique?
* Hostname is the name which is assigned to a vm or a computer.
* It must be unique in each network to indentify systems during ssh connections, and so that user and systems can communicate. 
* They are used in logs and monitoring tools.

1.2 What is the difference between Static vs Transient Hostname in Linux systemd?
* Static hostname is permanently stored in the /etc/hostname, it is set using "hostnamectl set-hostname new-name" and persists after reboot
* Transient is a temporary hostname which is often assigned by the DHCP and is lost after a reboot.

1.3 Which configuration file stores the system hostname and what command can be used to display the current hostname without any arguments?
* The hostname is stored in /etc/hostname and is displayed using "hostname"

1.4 What error message would you see if the SSH service is not running on a target VM? How would you diagnose and resolve it?
* If the ssh isn't running we see a message that says "SSH: CONNECT TO HOST <IP> PORT 22:CONNECTION REFUSED"
* To resolve this we can use "sudo systemctl status ssh" to check the status and to either start or enable the ssh if required with "sudo systemctl start/enable ssh"
* And if its not installed we install it using "sudo apt install openssh-server"

1.5: Why is it necessary to update /etc/hosts after updating hostnames? What could break if you skip this step?
* /etc/hosts must be updated so the new hostname correctly maps to the system’s IP address. If skipped, you may get hostname resolution errors (e.g., sudo: unable to resolve host) and some services or scripts may fail.

1.7 The script uses -euo pipefail at the top. Explain what each flag (-e, -u, -o pipefail) does and why using them is considered good practice?
* -e: Exit if a command fails.
* -u: Error on unset variables.
* -o pipefail: Fail if any command in a pipeline fails.
 This makes scripts safer and prevents hidden errors.

1.8 What security concern arises from storing a plaintext password in a Bash script? Suggest two alternative, more secure approaches.
* Plaintext passwords in scripts can be read by anyone with file access, creating a security risk.
Two safer alternatives:
* SSH key-based authentication
* Using a secure credential/secret manager or protected environment variables

