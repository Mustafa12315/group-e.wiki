## mgmt-e
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/49e9abef-192a-4dde-ba10-2a75c72c6d42" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/d844d3e0-d5b0-4618-9eb9-2c854addc75f" />

- Puppet is using 48% of RAM. Not unusual but interesting

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/4edbe7da-4c43-45b7-a931-eb0336466dd2" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/2b44207e-ff36-4799-bf43-9bcd4a4f6e57" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/0a775cd8-73d2-4598-a080-743d2d494d5e" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/72c1767a-9159-4fd3-bcc7-28f1b95d0994" />

- Shows that an unknown user (oe2student) has logged in multiple times adn has been logged in on days which we had attacks present

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/d8c7ba8a-8a62-40bc-9c55-cb3e1926c3b5" />

- No unusual cron jobs found on mgmt or any other servers

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/5860cec1-eb02-40aa-a314-eca6894913b5" />

**On mgmt and all servers:**
- No iptables firewall rules are active.
- Default policy is ACCEPT.
- Any service listening on the server can potentially be reached if Azure NSGs or another external firewall don't block it.

## app-e
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/8ad6e393-0d61-4071-aa81-12e3d0ad5f63" />

-  Shows us the simulated disk space attack that occurred on Jun08


<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/8d5a4285-3c74-4f44-ab19-6c94369ab429" />

- Shows that the sim disk attack service is still active and running which is a problem and unusual as I was sure I had fully solved that issue

**Sim disk attack investigation**

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/0ecfe3ed-c44c-418f-a3d9-d7c2f93a84db" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/8eba07f2-44e1-4a83-bcb2-6f1b26998707" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/11ac8598-1a23-4f69-a7d1-89de6a3fb89d" />

- Service executes a script (usr/local/bin/sim_disk_attack.sh) every 10 seconds and creates files/directories under /var/tmp/diskbomb
- Script has already been deleted so the service currently does nothing but the services itself should have been disabled/deleted upon first finding
- Has now been removed

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/9c98f6e4-3495-4c5f-990e-4fd289215876" />

- Unknown user logged in many times including days of attacks

## db-e

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/2ac8ca69-d50e-4fb4-9734-d5f3f2adecd2" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/be99064c-3841-42f4-9e78-1e7cf8c4d389" />


- Shows that the sim disk attack service is still active and running here as well which is odd
- Disk attack service follows the same structure as app-e
- Shows that an unknown user (oe2student) was logged in on Jun 08. The same day of the disk attack
- Has since been removed

## backup-e

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/73b35695-4c27-4a24-8476-065f806739ab" />

- Tells us grafana is the heaviest on CPU and memory which makes perfect sense


<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/565bd00b-e122-4945-9927-2cfea6969c44" />

- Nothign unusual here as backupuser is the user we created to perform the backups from hosts to backup-e
