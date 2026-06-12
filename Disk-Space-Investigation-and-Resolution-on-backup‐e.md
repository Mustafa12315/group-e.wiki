Refers: https://request.op-bit.nz/Ticket/Display.html?id=117

During routine monitoring activities, Nagios generated a critical disk space alert on the backup server (backup-e). The alert indicated that available disk space had fallen below the configured threshold, requiring immediate investigation to prevent backup failures and service disruption.

### Alert Received

Nagios reported:

DISK CRITICAL - free space: 885MB (3%)

Screenshot:

<img width="1240" height="40" alt="image" src="https://github.com/user-attachments/assets/7c603aab-e498-44e6-a417-3e571dbd6671" />

### Step 1: Verify Disk Utilisation

The overall filesystem usage was reviewed to confirm the alert.

Command used:
```bash
df -h
```
Screenshot:

<img width="465" height="165" alt="image" src="https://github.com/user-attachments/assets/4c1e21ae-2659-430c-b3d0-d9cabd5405f4" />

Results confirmed that the root filesystem was nearly full.


### Step 2: Identify Large Directories

Disk usage analysis was performed to identify which directories were consuming the most storage.

Command used:
```bash
sudo du -xh / | sort -rh | head -20
```
Screenshot:

<img width="532" height="329" alt="image" src="https://github.com/user-attachments/assets/3b9608b3-be3c-423b-8534-c6fa215aad30" />

Analysis showed that the majority of storage consumption was located within the backup storage directories.

### Step 3: Review Backup Retention

The backup repository was inspected to determine the number of stored backup snapshots.

Command used:
```bash
ls -1 /home/backup/backup-e/backup | sort
```
Screenshot:

<img width="561" height="324" alt="image" src="https://github.com/user-attachments/assets/3b4b33b9-5d3d-4ae3-8417-a434ce4e5561" />

The server was storing multiple backup snapshots generated every six hours.

### Step 4 : Investigate Remote Log Backups

Additional storage consumption was identified within archived remote log backups.

Command used:
```bash
sudo du -sh /home/backup/mgmt-e/mgmt-remote-logs/*
```

Screenshot:

<img width="531" height="702" alt="image" src="https://github.com/user-attachments/assets/d71bc2f9-b0ea-4187-adf5-f1d5fa2d9fb2" />

Most log snapshots were approximately 50–80 MB in size. However, two abnormal snapshots were identified

### Step 5 : Remove Old Backup Snapshots
To recover storage space, older backup snapshots were removed while keeping recent recovery points.
Command used:
```bash
cd /home/backup/backup-e/backup

sudo rm -rf $(ls -1 | sort | head -n -8)
```
This retained the newest backup snapshots and removed older backups no longer required.
Screenshot:
<img width="577" height="32" alt="image" src="https://github.com/user-attachments/assets/11ba481e-c401-4063-81e0-d1133df73003" />


### Step 6: Remove Old Remote Log Snapshots

Old remote log archives were also removed.

Command used:
```bash
cd /home/backup/mgmt-e/mgmt-remote-logs

sudo rm -rf $(ls -1 | sort | grep -v current | head -n -8)
```
Screenshot:

<img width="680" height="28" alt="image" src="https://github.com/user-attachments/assets/aeb4fcf2-3772-4566-9397-312dda9f2f4e" />

### Step 7: Implement Backup Retention Policy
To prevent the issue from recurring, automated retention cleanup was added directly to the backup script.

File modified:
```bash
/usr/local/bin/backup-backup-e.sh
```
The following Retention logic was used:
```bash
# Retention cleanup - keep latest 8 backup snapshots
cd /home/backup/backup-e/backup && rm -rf $(ls -1 | sort | head -n -8)

# Retention cleanup - keep latest 8 remote log snapshots
cd /home/backup/mgmt-e/mgmt-remote-logs && rm -rf $(ls -1 | sort | grep -v current | head -n -8)
````

### Root Cause
The backup server was configured to create backup snapshots every six hours. Over time, backup archives accumulated without an automated retention policy to remove older snapshots.

Additionally, two remote log backup snapshots contained unusually large log data, further increasing storage utilisation.

As a result, available disk space fell below Nagios critical thresholds

### Resolution

Older backup snapshots and archived log backup snapshots were reviewed and removed to recover storage capacity.

Commands used:
```bash
sudo rm -rf <old backup directories>
```

and

```bash
sudo rm -rf <old remote log snapshots>
```
A retention strategy was also planned to ensure only a limited number of recent backup snapshots would be retained going forward.

``
group-e@backup-e:/home/backup/mgmt-e/mgmt-remote-logs$ nano /usr/local/bin/backup-backup-e.sh
``

<img width="733" height="721" alt="image" src="https://github.com/user-attachments/assets/ae2be5d5-3ff0-424d-882d-29f48c66270a" />


### Validation

Disk utilisation was rechecked following cleanup activities.

Command used:
```bash
df -h
```

<img width="455" height="166" alt="image" src="https://github.com/user-attachments/assets/aa43fc94-25b7-4ceb-b5cb-36f02d4abaa0" />

Nagios monitoring was reviewed to confirm that disk usage returned to acceptable levels and that the critical alert cleared successfully.

<img width="480" height="457" alt="image" src="https://github.com/user-attachments/assets/8fe22c06-9d79-40fe-8335-c0602add7bd2" />


Lessons Learned
* Backup retention policies should be implemented from the beginning.
* Automated cleanup routines help prevent storage exhaustion.
* Disk utilisation monitoring provides early warning before service impact occurs.
* Regular review of backup growth trends is important when frequent backup schedules are used.
* Log backup archives should be monitored to identify abnormal growth before they consume excessive storage.