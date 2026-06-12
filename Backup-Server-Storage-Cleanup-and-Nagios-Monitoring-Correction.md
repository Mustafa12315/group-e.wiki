Refers: https://request.op-bit.nz/Ticket/Display.html?id=117

Issue Description:

During routine monitoring, Nagios generated alerts relating to the backup server. Investigation was performed to determine whether the issue was caused by excessive system load, backup growth, or monitoring configuration errors.

## Step 1: Review Backup Server Storage Utilisation

Disk usage within user home directories was reviewed to identify excessive storage consumption.

Command used:
```bash
sudo du -sh /home/* 2>/dev/null
```

<img width="377" height="80" alt="1" src="https://github.com/user-attachments/assets/ce03416c-fe8f-4594-ac67-9ad71ea75910" />

Results showed that backup storage was consuming the majority of available disk space.

## Step 2:Identify Backup Storage Usage

The backup repository was analysed to determine storage consumption.

Command used:
```bash
sudo du -sh /home/backup/backup-e/*
```

Screenshot:

<img width="422" height="27" alt="2" src="https://github.com/user-attachments/assets/682bb45c-053b-4be1-8db2-aacab9f27bca" />

## Step 3: Review Individual Backup Snapshots

Backup snapshot sizes were examined.

Command used:
```bash
sudo du -sh /home/backup/backup-e/backup/*
```
Screenshot:

<img width="451" height="615" alt="3" src="https://github.com/user-attachments/assets/45b0cfc9-a2cf-4368-8605-4e690fd73acc" />


## Step 4:Review Backup Schedule

The backup schedule was reviewed to verify how frequently backups were being generated.

Command used:
```bash
sudo crontab -l
```
Screenshot:

<img width="615" height="257" alt="4" src="https://github.com/user-attachments/assets/c1425633-c681-46df-9acc-706330ef785f" />

The backup job was configured to execute every six hours.

## Step 5: Remove Older Backup Snapshots

Older backup snapshots were removed to recover storage space while retaining recent recovery points.

Commands used:
```bash
cd /home/backup/backup-e/backup
```
sudo rm -rf 2026-05-*
sudo rm -rf 2026-06-01*
sudo rm -rf 2026-06-02*
sudo rm -rf 2026-06-03*
sudo rm -rf 2026-06-04*
```

Screenshot:

<img width="367" height="107" alt="5" src="https://github.com/user-attachments/assets/a298a54c-fa29-4a8a-b23a-21bcbc613c4b" />

The cleanup reduced storage consumption significantly while maintaining recent backup copies.

## Step 6: Verify Disk Recovery

Disk utilisation was reviewed following cleanup activities.

Command used:
```bash
df -h
```

Screenshot:

<img width="448" height="162" alt="6" src="https://github.com/user-attachments/assets/6c3201e9-e4c0-4e57-97be-3f4b91ee8aa0" />

## Step 7: Investigate Nagios Load Monitoring

The Nagios load monitoring plugin was manually tested.

Command used:
```bash
/usr/lib/nagios/plugins/check_load
```
Screenshot:

<img width="610" height="66" alt="1" src="https://github.com/user-attachments/assets/fe8425f8-72ab-488a-8a27-e6dbeb1f5a10" />
The plugin responded normally, indicating the command itself was functioning correctly.

##Step 8: Review NRPE Configuration

The NRPE configuration was reviewed to verify monitoring thresholds.

Command used:
```bash
sudo grep check_load /etc/nagios/nrpe.cfg
```
Screenshot:

<img width="672" height="46" alt="2" src="https://github.com/user-attachments/assets/d5b32974-2abe-422b-b170-28546af43354" />

The configuration contained unusually low warning and critical thresholds.

## Step 9: Correct Load Thresholds
The load monitoring thresholds were adjusted to values appropriate for the backup server.

<img width="558" height="103" alt="3" src="https://github.com/user-attachments/assets/03d4fb3a-dbb1-4291-ac5a-a58700b0da16" />

## Step 10: Validate Monitoring Configuration
The updated load check was executed manually.
Command used:
```bash
/ usr/lib/nagios/plugins/check_load -w 5,4,3 -c 10,6,4
```
Screenshot:

<img width="917" height="77" alt="4" src="https://github.com/user-attachments/assets/db557315-4839-4bed-b685-5e81300480c6" />

## Root cause:
Root Cause

Two contributing factors were identified:

1. Excessive accumulation of backup snapshots caused unnecessary storage consumption.
2. The NRPE load monitoring configuration contained thresholds that were significantly lower than normal operating values, generating false alerts.


### Resolution:

The issue was resolved by:
* Removing older backup snapshots.
* Recovering approximately 14GB of disk space.
* Reviewing backup growth.
* Correcting NRPE load thresholds.
* Validating Nagios monitoring functionality.

### Outcome: 
* Disk utilisation reduced from critical levels.
* Approximately 14GB of storage was recovered.
* Backup operations continued normally.
* Nagios load monitoring returned to expected behaviour.
* False alerts were eliminated.