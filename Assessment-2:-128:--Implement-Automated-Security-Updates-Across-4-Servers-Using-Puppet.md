## Reference : https://request.op-bit.nz/Ticket/Display.html?id=128

The manager requested a Puppet-based solution to automate package update checks across all four Ubuntu 22.04 servers. The objective was to ensure that security updates could be identified regularly and that update activity was logged for auditing and troubleshooting purposes.

### The solution required:

1. A Puppet module to automate apt-get update
2. Execution every 48 hours
3. Storage of update logs in /var/log/system_updates/
4. Deployment to all four servers:
    * mgmt-e
    * app-e
    * db-e
    * backup-e
5. Verification of idempotency
6. Validation that logging and scheduling were functioning correctly

### Solution Design

A Puppet module named system_updates was developed.
The module performs the following tasks:

* Creates the directory /var/log/system_updates
* Deploys a shell script named run_apt_update.sh
* Creates a cron job that executes the update script automatically
* Stores update output in log files for auditing purposes


### Module Components
```text
system_updates/
├── manifests/
│   └── init.pp
└── files/
    └── run_apt_update.sh
```
<img width="820" height="109" alt="image" src="https://github.com/user-attachments/assets/90ff3782-f3a5-4feb-85f4-d215b3fb8bce" />


### Puppet Manifest
File: modules/system_updates/manifests/init.pp

Responsibilities:
* Create log directory
* Deploy update script
* Configure cron schedule* * Create log directory
* Deploy update script
* Configure cron schedule
<img width="802" height="449" alt="image" src="https://github.com/user-attachments/assets/43e07289-6f98-4645-ada3-13e440b01e40" />


### Update Script

File: modules/system_updates/files/run_apt_update.sh

Responsibilities:

*  Create log directory if required
*  Execute apt-get update
*  Record output into log files
*  Record completion timestamp

<img width="867" height="167" alt="image" src="https://github.com/user-attachments/assets/3026f16b-27a6-4522-92dc-e98e2e969b0e" />

## Deployment Process
### Step 1 – Create Puppet Module
A new Puppet module named system_updates was created within the Puppet environment.
Screenshot:

<img width="817" height="430" alt="image" src="https://github.com/user-attachments/assets/576bdb34-716d-44f6-9f38-7a3aa507ac28" />

### Step 2 – Create Puppet Manifest
The manifest was configured to:

* Create /var/log/system_updates
* Deploy update script
* Configure scheduled execution

Screenshot:

<img width="856" height="145" alt="image" src="https://github.com/user-attachments/assets/630c02f7-0cff-4c42-b30a-d81156451999" />

### Step 3 – Create Update Script

A shell script was developed to perform:

``
apt-get update
``

and write results to:

``
/var/log/system_updates/
``

Screenshot:

<img width="973" height="598" alt="image" src="https://github.com/user-attachments/assets/8749fd33-4b4a-485a-bf2d-ba4103979f98" />


### Step 4 – Deploy Module to Nodes

The module was included in:

* node 'db-e.oe2.org.nz'
* node 'app-e.oe2.org.nz'
* node 'backup-e.oe2.org.nz'
* node 'mgmt-e.oe2.org.nz'

Screenshot:

<img width="450" height="838" alt="image" src="https://github.com/user-attachments/assets/6a7f94b7-5f8b-40b3-9737-dead44a5b111" />

### Step 5 – Apply Puppet Configuration

Puppet agents were executed on all four servers.

Command used:

sudo puppet agent -t

1. Mgmt
<img width="1027" height="673" alt="image" src="https://github.com/user-attachments/assets/28e82c22-1853-410c-858d-1ad2b561d19d" />

2. Db

<img width="997" height="267" alt="image" src="https://github.com/user-attachments/assets/28ebcc28-256e-4fca-b7b2-61ecaf71bd07" />

and then 

<img width="1105" height="826" alt="image" src="https://github.com/user-attachments/assets/a32d805e-badd-4313-8f07-cfbfdf85e9e9" />

3. App

<img width="1059" height="266" alt="image" src="https://github.com/user-attachments/assets/937d9d6e-9d7b-4480-9016-8da3d9b0f31f" />

and 

<img width="391" height="47" alt="image" src="https://github.com/user-attachments/assets/9dde8e74-aba2-4466-bd8e-64544608b717" />

4. Backup

<img width="941" height="682" alt="image" src="https://github.com/user-attachments/assets/06543527-0bf3-4f0c-8ede-d66679099fb0" />

## Testing and Validation
### Test 1 – Puppet Deployment

Objective:
Verify Puppet successfully deploys resources.
Result:
Puppet created:
* Log directory
* Update script
* Scheduled cron job
Outcome:
**PASS**


### Test 2 – Cron Job Verification
Command:

``
 sudo crontab -l
``

Result:

``
0 0 */2 * * /usr/local/sbin/run_apt_update.sh
``

Outcome:
PASS

Screenshot:

<img width="391" height="47" alt="image" src="https://github.com/user-attachments/assets/9dde8e74-aba2-4466-bd8e-64544608b717" />

<img width="378" height="36" alt="image" src="https://github.com/user-attachments/assets/9ee0d51c-e4e2-4dfe-8f77-14d4c639f0ef" />

<img width="1310" height="58" alt="image" src="https://github.com/user-attachments/assets/72635a0a-d45e-408c-bf6f-50d77cc5311c" />

Test 3 – Log Directory Verification

Command:

``
ls -ld /var/log/system_updates
``

Result:
Directory successfully created.

Outcome:
**PASS**

Screenshot:

<img width="1662" height="556" alt="image" src="https://github.com/user-attachments/assets/a5bc403b-5ea6-43e7-a3d7-4cbb12480b91" />


### Test 4 – Script Verification

Command:

``
sudo /usr/local/sbin/run_apt_update.sh
``

Result:
Script executed successfully and produced log output.

Outcome:
**PASS**

Screenshot:

<img width="1536" height="551" alt="image" src="https://github.com/user-attachments/assets/91483115-767d-4364-8add-40431a86e67f" />

### Test 5 – Log File Verification

Command:

``
sudo tail -20 /var/log/system_updates/apt-update-$(date +%F).log
``

Result:
Log entries confirmed update activity and execution timestamps.

Outcome:
**PASS**

Screenshot:

<img width="1840" height="859" alt="image" src="https://github.com/user-attachments/assets/d6a437db-2d48-464a-a7da-0dffe4ce12bb" />


### Test 6 – Idempotency Verification

Command:

``
sudo puppet agent -t
``

The command was executed a second time after deployment.

Result:

No additional resources were created.

The module remained in the desired state.

Outcome:
**PASS**

Screenshot:

<img width="1887" height="1017" alt="image" src="https://github.com/user-attachments/assets/b7dd8935-8e91-49c1-b5dc-ac73ce1482d6" />


## Troubleshooting
### Issue 1 – Puppet Cron Parameter Errors

During implementation, Puppet generated errors when unsupported cron parameters were used.

Error examples included:

* weekday is not a valid weekday
* no parameter named 'day'

<img width="942" height="383" alt="image" src="https://github.com/user-attachments/assets/7ebdc7b1-2a66-46d6-bad9-0dbc11a025b5" />

### Resolution:

The cron schedule was modified to use supported Puppet cron parameters.

<img width="807" height="417" alt="image" src="https://github.com/user-attachments/assets/ef507c60-7d3f-404b-9dc0-a97453b3cd48" />

Outcome:
**Resolved successfully.**

### Issue 2 – Apt Lock File

During testing on app-e, the update script reported:
* Could not get lock /var/lib/apt/lists/lock

Investigation identified a long-running apt-get process holding the lock.

<img width="634" height="203" alt="image" src="https://github.com/user-attachments/assets/5973f441-eaf0-45f3-92ca-b0af30da11a6" />

Diagnostic commands:

* ps -fp <PID>

<img width="568" height="46" alt="image" src="https://github.com/user-attachments/assets/228c8159-6912-4654-a12d-4463aeb76504" />

* strace -p <PID>

<img width="641" height="169" alt="image" src="https://github.com/user-attachments/assets/1739112c-81b0-4414-92d2-e6ed9577777a" />

### Resolution:

The stalled process was terminated and the update script was executed again successfully.
<img width="674" height="199" alt="image" src="https://github.com/user-attachments/assets/a1846439-0e81-4a26-9eb7-4113aedca0cc" />

Outcome:
**Resolved successfully.**


### Issue 3 – OwnCloud Database Connectivity

During Puppet execution, unrelated OwnCloud configuration tasks failed due to a database connectivity issue.

Investigation determined that MariaDB had reverted to:

* bind-address = 127.0.0.1

which prevented remote connections.

### Resolution:

The Puppet-managed MariaDB configuration was updated to:
* bind-address = 0.0.0.0

MariaDB was restarted and connectivity was restored.

<img width="689" height="236" alt="image" src="https://github.com/user-attachments/assets/bf4e2828-1812-475f-99da-4991b4302f3d" />

Outcome:
**Resolved successfully.**

****Note:****
****This issue was unrelated to the system_updates module.****

### Outcomes

The system_updates Puppet module was successfully developed, deployed, and validated across all four Ubuntu 22.04 servers.

The solution achieved the following objectives:

* Automated apt-get update scheduling
* Centralised update logging
* Successful Puppet deployment
* Idempotent configuration management
* Multi-server consistency
* Successful validation on all target systems

All ticket requirements were met


