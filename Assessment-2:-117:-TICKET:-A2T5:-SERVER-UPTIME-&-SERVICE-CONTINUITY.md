Refers: https://request.op-bit.nz/Ticket/Display.html?id=117

Another Incident1: https://github.com/Mustafa12315/group-e/wiki/MGMT%E2%80%90E-Disk-Full-(rsyslog-Log-Explosion)

Another Incident2: https://github.com/Mustafa12315/group-e/wiki/Backup-Server-Storage-Cleanup-and-Nagios-Monitoring-Correction

Another Incident3: https://github.com/Mustafa12315/group-e/wiki/Disk-Space-Investigation-and-Resolution-on-backup%E2%80%90e

Monitor all assigned servers. Keep services running. Report failures.

## Step 1: Open Nagios
### Check Hosts:
<img width="1611" height="412" alt="image" src="https://github.com/user-attachments/assets/20bb8742-58bf-4b4c-9be2-836c149a2468" />
All the hosts were up :
* app-e.oe2.org.nz
* backup-e.oe2.org.nz
* db-e.oe2.org.nz
* mgmt-e.oe2.org.nz

### Check Services:
<img width="1570" height="653" alt="image" src="https://github.com/user-attachments/assets/c35827b9-c565-41fe-ac54-840da699e4f0" />
All the services are OK other than 2 which are on backup-e:
1. CPU Load WARNING
2. Disk Space WARNING

### Check Event Log and Alerts:
When reviewing the Alert History and Event logs, the following error was encountered:
<img width="952" height="621" alt="image" src="https://github.com/user-attachments/assets/8875a243-6cc1-4c3c-ba5b-14d268249629" />
## Incidents Logged:
### CPU WARNING:
A temporary CPU Load warning was observed on backup-e but automatically recovered. Current status is OK
<img width="1174" height="677" alt="image" src="https://github.com/user-attachments/assets/1b2f917c-b546-4ab2-a8ad-375da4c866dd" />

### Disk WARNING:
<img width="1190" height="704" alt="image" src="https://github.com/user-attachments/assets/f8a07c38-dc3a-403d-abac-23b7bd20cb58" />

This means that the backup only has about 5GB free space and only 17% disk remains. Nagios threshold has been exceeded , but the service is still operational.

### Nagios Alert History/ Even Log Error:

When reviewing the Page the following problem was encountered:

<img width="952" height="621" alt="image" src="https://github.com/user-attachments/assets/8875a243-6cc1-4c3c-ba5b-14d268249629" />
Investigation was carried out on the monitoring server (mgmt-e).
The following checks were performed:
1. Verified that the Nagios server was running properly:

<img width="1007" height="411" alt="image" src="https://github.com/user-attachments/assets/7993ef47-e15e-4d7a-8f46-4554d8f42e4b" />

2. Verified that the Log file existed:

<img width="427" height="75" alt="image" src="https://github.com/user-attachments/assets/36d3286a-bf3d-47f0-be5e-82edea345004" />

3. Confirmed that Nagios was configured to use the correct log file.

<img width="568" height="108" alt="image" src="https://github.com/user-attachments/assets/11eccf1e-8917-406b-8a15-a67170c886da" />

It was discovered that the Apache user could not access the Nagios log directory due to insufficient directory permissions:
<img width="480" height="32" alt="image" src="https://github.com/user-attachments/assets/5db3f610-cf06-44e9-abd9-6b095c45ea54" />

### Root Cause:
The Nagios log directory permissions prevented the Apache service account(www-data) from traversing the directory and accessing the log file required by the Alert History and Event Log reporting Functions.

Corrective Actions Performed:
1. Added the Apache user(www-data) to the Nagios group
<img width="520" height="31" alt="image" src="https://github.com/user-attachments/assets/48d1067c-3223-4ac1-977c-7e711cc065ac" />

2. Reviewed Nagios Log file and directory permissions
<img width="443" height="64" alt="image" src="https://github.com/user-attachments/assets/c2997dbd-7a72-41fe-bf89-6b914477bd73" />

3. Restarted Apache and Nagios Services:
<img width="351" height="37" alt="image" src="https://github.com/user-attachments/assets/8050a430-bd1a-499f-8880-0296988ff9b5" />

4. Performed validation testing to confirm the access to the log file.
<img width="1298" height="997" alt="image" src="https://github.com/user-attachments/assets/a7b36520-e32c-4962-9891-169892c02d4e" />

###  Testing in Nagios:
#### Alert History:

<img width="741" height="404" alt="image" src="https://github.com/user-attachments/assets/fe95b3c8-9a98-4985-a05b-73968acf83d3" />

#### Event Log:

<img width="771" height="635" alt="image" src="https://github.com/user-attachments/assets/d623f07a-5fd2-42a6-9382-720d80549f8b" />

This issue only affected the Nagios reporting functionality and the Nagios Monitoring remained operational through the monitoring period and all monitoring checks continued to execute successfully.
