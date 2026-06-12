# Refers: https://request.op-bit.nz/Ticket/Display.html?id=117

## Issue Description

During routine monitoring activities, Nagios generated service alerts indicating potential issues on the management server (mgmt-e). Investigation was performed to determine whether the issue was related to Nagios configuration, monitoring services, or underlying system resource constraints.

---

## Step 1: Verify Nagios Service Status

The Nagios service was reviewed to confirm that monitoring services were running correctly.

Command used:

```bash
sudo systemctl status nagios4
```

Screenshot:

<img width="600" height="108" alt="1" src="https://github.com/user-attachments/assets/f1ce9f43-b3f2-456e-bc8c-aede5f0df38d" />

The Nagios service was confirmed to be active and running.

---

## Step 2: Verify Nagios Status File

The Nagios status file was reviewed to confirm that monitoring data was being generated correctly.

Command used:

```bash
sudo ls -l /var/lib/nagios4/status.dat
```

Screenshot:

<img width="573" height="32" alt="2" src="https://github.com/user-attachments/assets/b09b5e09-6d6f-4f54-bfc3-a99d39785211" />

The status.dat file was present and being maintained by the Nagios service.

---

## Step 3: Review Nagios Logs

Recent Nagios activity was reviewed to identify any monitoring-related errors.

Command used:

```bash
sudo journalctl -u nagios4 -n 50
```

Screenshot:

<img width="566" height="397" alt="3" src="https://github.com/user-attachments/assets/539d068f-6b07-4536-960a-8e0067ac7475" />

The logs confirmed that Nagios was actively monitoring hosts and generating service alerts.

---

## Step 4: Validate Nagios Configuration

The Nagios configuration was validated to ensure there were no configuration errors.

Command used:

```bash
sudo nagios4 -v /etc/nagios4/nagios.cfg
```

Screenshot:

<img width="588" height="417" alt="4" src="https://github.com/user-attachments/assets/9f989106-2856-464a-8a7e-e63465944508" />

The configuration verification completed successfully with no warnings or errors detected.

---

## Step 5: Review Disk Utilisation

Disk utilisation was reviewed to determine whether storage constraints were affecting monitoring services.

Command used:

```bash
df -h
```

Screenshot:

<img width="458" height="156" alt="6" src="https://github.com/user-attachments/assets/16bfc9d1-f499-415d-85c6-86677ff5d7bc" />

The root filesystem was operating at 100% utilisation, confirming that disk exhaustion was affecting normal system operations.

```text
Filesystem      Size  Used Avail Use%
/dev/root        29G   29G     0 100%
```

This indicated that disk exhaustion was likely contributing to system issues.

---

## Step 6: Clean Historical Logs

Historical logs were reviewed and cleaned to recover storage space.

Commands used:

```bash
sudo journalctl --vacuum-time=2d

sudo truncate -s 0 /var/log/apache2/access.log
sudo truncate -s 0 /var/log/apache2/error.log
sudo truncate -s 0 /var/log/nagios4/nagios.log
```

Screenshot:

<img width="810" height="351" alt="7" src="https://github.com/user-attachments/assets/f8cb3f5e-849d-4755-93e8-c79c77cf1216" />

Old journal entries and large log files were cleaned to reduce disk usage.

---

## Step 7: Investigate Disk Usage

Disk usage analysis was performed to identify which directories were consuming the most storage.

Command used:

```bash
sudo du -xh / | sort -rh | head -20
```

Screenshot:

<img width="410" height="315" alt="9" src="https://github.com/user-attachments/assets/fff74312-c9bc-4fac-a194-ce923ac9ecb1" />

Analysis identified the following high-consumption directories:

```text
/var                 25G
/var/log             24G
/var/log/remote      12G
/var/log/remote/backup-e 12G
```

This indicated that remote log storage was the primary source of disk consumption.

---

## Step 8: Identify Large Log Files

Large files within the remote log directory were identified.

Command used:

```bash
sudo find /var/log/remote/backup-e -type f -size +100M -ls
```

Screenshot:

<img width="833" height="30" alt="10" src="https://github.com/user-attachments/assets/690735e5-3889-4a16-81a3-76cfcc6a584b" />

The investigation identified a single oversized log file:

```text
/var/log/remote/backup-e/rsyslogd.log
```

The file had grown to approximately 12GB.

---

## Step 9: Review Remote Log Storage

The remote logging structure was reviewed.

Commands used:

```bash
sudo ls -lah /var/log/remote

sudo find /var/log/remote/backup-e -type f | head -20

sudo du -sh /var/log/remote/backup-e

sudo find /var/log/remote/backup-e -type f -exec du -h {} + | sort -rh | head -20
```

Screenshots:

<img width="393" height="105" alt="11" src="https://github.com/user-attachments/assets/b4edba5b-6c7c-4b2b-abf4-2faa0144a155" />
<img width="525" height="317" alt="12" src="https://github.com/user-attachments/assets/bc7ec8a2-4e45-47d8-ac15-1fa1e1db8dd1" />
<img width="938" height="588" alt="14" src="https://github.com/user-attachments/assets/0e8d3f58-8724-42d9-bcbf-583621bbc9f1" />
<img width="705" height="347" alt="13" src="https://github.com/user-attachments/assets/9f2ce6d8-0d04-49dd-947e-66d298785899" />

The investigation confirmed that rsyslogd.log was responsible for the majority of storage consumption within the remote logging directory.

---

## Step 10: Review Log Errors

The contents of the large log file were reviewed.

Command used:

```bash
sudo tail -50 /var/log/remote/backup-e/rsyslogd.log
```

Screenshot:

<img width="936" height="272" alt="image" src="https://github.com/user-attachments/assets/cceb9d9c-6ec4-4358-9f13-e7c3a7e7cfe8" />

The log contained repeated messages indicating storage exhaustion:

```text
No space left on device
```

This confirmed that excessive log growth had exhausted available disk space.

---

## Step 11: Truncate Oversized Log File

The oversized log file was truncated to recover storage space.

Command used:

```bash
sudo truncate -s 0 /var/log/remote/backup-e/rsyslogd.log
```

Screenshot:

<img width="538" height="20" alt="image" src="https://github.com/user-attachments/assets/7c803f04-c054-4b13-b595-4222d9fe03b7" />


The log file was reduced to zero size while preserving the file itself for continued logging operations.

---

## Step 12: Validate Recovery

Disk utilisation was reviewed following cleanup activities.

Command used:

```bash
df -h
```

Screenshot:

<img width="547" height="171" alt="16" src="https://github.com/user-attachments/assets/10041ff9-3fca-4231-b007-ce3f04ce7f67" />

Results showed:

```text
Before:
100% used
0 available

After:
61% used
12GB available
```

The cleanup successfully restored sufficient disk space and normal server operation.

---

## Root Cause

The issue was caused by excessive growth of the remote logging file:

```text
/var/log/remote/backup-e/rsyslogd.log
```

The file expanded to approximately 12GB, consuming available disk space and causing the root filesystem to reach 100% utilisation.

---

## Resolution

The issue was resolved by:

* Reviewing Nagios service status and configuration.
* Investigating disk utilisation.
* Identifying the oversized rsyslog log file.
* Cleaning archived journal logs.
* Truncating large log files.
* Verifying available disk space recovery.

---

## Outcome

The management server returned to normal operation following cleanup activities.

Results achieved:

* Disk utilisation reduced from 100% to 61%.
* Approximately 12GB of storage was recovered.
* Nagios monitoring continued operating normally.
* Status files were updating correctly.
* No configuration errors were identified.

---

## Lessons Learned

* Remote log storage should be reviewed regularly.
* Large log files can consume disk space rapidly if not monitored.
* Disk utilisation monitoring provides early warning of storage issues.
* Regular log rotation and retention management should be maintained.
* Monitoring systems should be investigated promptly when storage-related alerts occur.
