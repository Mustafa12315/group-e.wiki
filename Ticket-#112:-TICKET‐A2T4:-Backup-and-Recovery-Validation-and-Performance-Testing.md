## 1.1 Puppet Configuration (/etc/puppet)
Backups of the Puppet configuration directory (/etc/puppet) reside on backup-e under /home/backup/mgmt-e/mgmt-nagios/, produced nightly via a scheduled rsync job that runs as backupuser. The job pulls the directory tree from mgmt-e to the backup server over SSH using key-based authentication. During this drill it was discovered that the backup job was being invoked without the correct user context, causing files with restricted permissions to be silently omitted. Restoration is performed by rsyncing the dated snapshot directory from backup-e back to a staging path on mgmt-e (/var/tmp/restore), then reviewing the diff against the live tree before promoting to /etc.

## 1.2 Nagios (/etc/nagios4)
The Nagios configuration backup follows the same architecture as Puppet — nightly rsync from mgmt-e to backup-e:/home/backup/mgmt-e/mgmt-nagios/ running as backupuser. The most recent snapshot at time of drill was approximately 17 hours old, predating the drill by nearly three hours beyond the 6-hour RPO target. Restoration involves copying the snapshot back to mgmt-e via rsync and diffing against the live /etc/nagios4 tree to confirm completeness before cutover. The same missing-file issue observed in the Puppet drill was present here, caused by the same incorrect user context during backup execution.

## 1.3 MariaDB — Full Server Dump
MariaDB is backed up via a full server-level mysqldump, stored on backup-e. This produces a monolithic SQL file covering all databases including system schemas (mysql, information_schema, performance_schema). Restoration involves copying the dump file to mgmt-e and importing via the mysql client. Because the dump includes system schemas, direct import into production requires care to avoid overwriting system state; the recommended restoration path for any single application database is to import into a named staging schema (e.g. restore_test) and validate data integrity before promoting. During this drill the import succeeded within target RTO but application-level validation was inconclusive because the dump format prevented direct comparison at schema level.

## 1.4 MariaDB — OwnCloud Database
The OwnCloud database backup is a targeted mysqldump of the owncloud schema only, stored alongside the full dump on backup-e. This is the preferred unit of restoration for OwnCloud-specific recovery scenarios. The backup file was copied from backup-e to mgmt-e using rsync over SSH, then imported into a restore_test schema. Data integrity was confirmed by querying the oc_users table and comparing row counts against the pre-failure reference screenshot. RPO was measured at 20 minutes, indicating a near-continuous or high-frequency backup schedule for this dataset.

## 1.5 OwnCloud User Data
OwnCloud user files (stored under the OwnCloud data directory) are backed up via rsync to backup-e on a nightly schedule. The measured RPO of 13 hours indicates the most recent snapshot was produced roughly mid-way through the previous day. Restoration is performed by rsyncing the snapshot directory back to mgmt-e. No service restart or application-level verification step was recorded in this drill; this is noted as a gap. The 13-hour RPO breaches the 6-hour target and represents the most significant RPO failure observed across all drills.

# Host Configuration 

## (etc/puppet)
### Scope:

### Pre-Conditions
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/b5c0df96-7e1a-4b87-8984-3f22f2cdf672" />


<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/92ae2bd1-87e6-4911-941d-e92ca06191e9" />


### Inject failure:
Failure is assumed, not executed.
No real system disruption is actually performed to preserve /etc.
### Detect

### Recover
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/be153391-44af-428f-854d-09a744cfa8ff" />
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/be153391-44af-428f-854d-09a744cfa8ff" />

- T-start: 2:50PM 02/06/26
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/f636a978-cdbd-4e6d-812f-b3fac5c395c1" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/0cc34aee-d156-45ce-abc0-e2f28c00cafc" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/fa1233cd-384e-41b9-b9a9-b7f41e719462" />

T.done= 4:47PM

### Measure
- RTO: 

### Findings 
- I found that the backup did not contain all essential data which can be seen from the diff command above comparing the orignal /etc/puppetlabs to the backup. This occurred as I was incorrectly calling rsync on the backup server but not using the correct user (backupuser). This caused the backup to be missing certain files due to permission issues.

## nagios (/etc/nagios4)

### Scope:

### Pre-Conditions
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/2e245865-d706-4a25-815d-e9c4ad65ed10" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/405596f5-6483-4a65-b9a8-b56ef47aee7b" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/a2e37152-fdb3-4c74-9e57-9dbbe8006d42" />

- Age of latest backup: 17hrs

### Inject failure:
Failure is assumed, not executed.
No real system disruption is actually performed to preserve /etc.

### Detect
- T_detect: 4:54 PM 03/06
### Recover
- T_start: 4:56PM

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/42ea4a7a-269a-4e27-931f-bf9413fe6b4c" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/ef4b7ba6-e294-49b4-ae06-03cb9d825f99" />

T_done: 5:29PM

### Measure
- RPO: 17hrs 54mins
- RTO: 33mins

### Findings 
- I found that the backup did not contain all essential data which can be seen from the diff command above comparing the orignal /etc/puppetlabs to the backup. This occurred as I was incorrectly calling rsync on the backup server but not using the correct user (backupuser). This caused the backup to be missing certain files due to permission issues.

## Mariadb:
### Scope:

### Pre-Conditions
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/49449c5a-f53b-4a79-abae-f82d2a9452ee" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/66973917-a257-472b-9bb9-b8dba16c951d" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/29bf1510-bd32-418d-bc67-a3169a7092b9" />


### Inject failure:

### Detect

### Recover
T_start: 6:00PM

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/393ad4ec-3381-45f6-bdc5-7289fa86160f" />

T_end: 6:29PM
### Finding:

The MariaDB backup is a full server-level dump including system schemas, not a service-specific database export.

- Impact:

Cannot directly validate application-level recovery (restore_test remains empty when restored at schema level).

- Risk:

Increased recovery complexity and unclear service-level RTO measurement.

## Mariadb 

### Pre conditions:
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/78648543-4487-4e9f-904b-c201e31803a6" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/d20844fd-9013-442a-a432-12aaf9c2edfc" />


### Inject failure
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/2a503df8-9f66-470a-b6b3-f50f1f40cbf0" />

<img width="779" height="auto" alt="image" src="https://github.com/user-attachments/assets/d3cca841-fc0d-4148-b304-e875f162b526" />

### Detect:

### Recover
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/6a3bd8e8-fa11-493e-93fd-15b7c1691e7e" />

- T_start: Jun  4 07:49:38 UTC 2026

<img width="830" height="auto" alt="image" src="https://github.com/user-attachments/assets/f96b679d-6daf-44b9-948a-014463695998" />

- T_done: Jun  4 08:01:38 UTC 2026

<img width="779" height="263" alt="image" src="https://github.com/user-attachments/assets/4b625b10-d6ac-4190-ae34-aa775d183ebc" />

### Measure
- RPO: 1hr 49mins
- RTO: 11mins

## Mariadb owncloud db
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/0061c42e-4ba0-4cb6-9ae6-11936c8814fb" />

- Recent backup

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/fe425a2d-f1d6-477d-a7b3-a0f216fd0327" />

- Current time and mariadb status

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/833f5bfd-08c9-4a88-a4da-5753482579e3" />

- What oc_users table looks like for ref

T_break: 9:15PM

T_detect: 9:20PM (Estimate)

T_start: 9:23PM


<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/71e21a50-7df3-4082-b94d-63fd89625cfb" />

-  Copied owncloud sql file from backup server

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/123734c2-9bff-4488-9703-0ae6a24bd388" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/89a45d7b-1783-4096-951f-9f07b41cf639" />

- Forcing mysql to place data in new Database (restore_test)
- Confirmed the data persisted fine accross the backup

T_done: 9:47PM

- RPO: 20mins
- RTO: 20mins
- Detect lag:

## Owncloud user data:
### Scope:

### Pre-Conditions
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/2651c960-a7f2-4fda-a2eb-db2fefd23867" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/0c042ddf-2634-4e87-bd74-0bb1e6effddc" />

### Inject failure:
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/c3d55fd7-a7df-4b3d-8aff-d4f0dee8520f" />

### Detect
- T_detect: 8:13PM

### Recover
- T_start: 8:16PM
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/9a96ac98-6be7-40f5-9be2-67cac12cd5eb" />


<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/ebf388e7-9e17-4728-b3d2-f806418660a4" />

- T_done: 8:32PM

### Measure
- RPO: 13hrs
-  RTO: 22mins

## Service: /etc/nagios (Slack notifier)
## Scope

### Pre-Conditions
<img width="473" height="182" alt="image" src="https://github.com/user-attachments/assets/3be05c0e-0d06-4ac5-86e7-44ea6df12919" />

### Inject failure:
<img width="553" height="76" alt="image" src="https://github.com/user-attachments/assets/45cde599-249d-491b-8e86-55e76f74d43b" />

### Detect
T_detect: 11:15AM

### Recover\

T_start: 11:18AM

<img width="552" height="222" alt="image" src="https://github.com/user-attachments/assets/ed755360-00d9-4d11-8920-08f2fb9a743c" />

<img width="554" height="74" alt="image" src="https://github.com/user-attachments/assets/5931ced6-3fb1-4403-a239-b2e6276787c6" />

- Verified Backup contains all the same sub directories and files as the original

T_done: 11:26AM
### Measure
- RPO: 5hrs
- RTO: 8mins

## Service: Owncloud user data: (/var/www/owncloud/data/ocuser20)
## Scope

### Pre-Conditions
<img width="561" height="213" alt="image" src="https://github.com/user-attachments/assets/0dd62954-0be8-4a72-9e16-260b9b722b77" />

- Time of last backup: 18:00 03/06/2026
- Current time: Jun  3 23:40
- Age of last backup: 5hrs 40mins

### Inject failure:
<img width="536" height="135" alt="image" src="https://github.com/user-attachments/assets/e0b30299-7e71-46be-b325-0ed4850ff534" />

### Detect
- T_detect: Jun  3 23:42:50 UTC 2026

### Recover
<img width="538" height="486" alt="image" src="https://github.com/user-attachments/assets/e5548150-5b34-489b-bd36-a62ee3f4218f" />

- T_start: 11:45AM

<img width="535" height="449" alt="image" src="https://github.com/user-attachments/assets/1a769e2f-26e3-4308-8825-1c2b3d3fb0aa" />

<img width="537" height="102" alt="image" src="https://github.com/user-attachments/assets/79c34e4f-84b0-400e-b838-462fff29f36e" />

- T_done: 12.09PM
### Measure
- RPO: 5hrs 40mins
- RTO: 24mins


## Service: Owncloud user data: (/var/www/owncloud/data/ocuser01)
<img width="561" height="79" alt="image" src="https://github.com/user-attachments/assets/4231de3a-0655-4949-b588-ee880b8784f7" />

- Age of last backup: 16mins

<img width="536" height="46" alt="image" src="https://github.com/user-attachments/assets/4e6b38a9-155b-4ad0-9ea8-a097887a531d" />

- Moved occuser 01 out of data folder to simulate failure

-T_detect: Thu Jun  4 00:21:19 UTC 2026

<img width="540" height="448" alt="image" src="https://github.com/user-attachments/assets/cd83b56f-1a7b-41d6-b6c9-f39b9bd6351d" />

- T_start: Thu Jun  4 00:21:55 UTC 2026

<img width="538" height="108" alt="image" src="https://github.com/user-attachments/assets/b96e7001-3bc7-4073-bce4-766d033e4fe0" />

- Confirmed data is identical

<img width="534" height="53" alt="image" src="https://github.com/user-attachments/assets/d4609338-7991-4c03-9d4e-c89115b2780f" />

- Moved user data back into data folder

- T_done: Thu Jun  4 00:24:30 UTC 2026

- RPO: 16mins
- RTO: 3mins
