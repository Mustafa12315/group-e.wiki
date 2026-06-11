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
system_updates/ 
├── manifests/ 
│   └── init.pp 
└── files/ 
     └── run_apt_update.sh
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
<img width="844" height="45" alt="image" src="https://github.com/user-attachments/assets/7b83a295-b00c-42b4-8a77-79b3953c445c" />

### Step 2 – Create Puppet Manifest
The manifest was configured to:

Create /var/log/system_updates
Deploy update script
Configure scheduled execution

Screenshot:
<img width="802" height="407" alt="image" src="https://github.com/user-attachments/assets/c2436912-694c-40a4-b8f1-af2c0a8b2020" />

### Step 3 – Create Update Script

A shell script was developed to perform:

apt-get update

and write results to:

/var/log/system_updates/

Screenshot:
[Insert Screenshot – Script Creation]

### Step 4 – Deploy Module to Nodes

The module was included in:

node 'db-e.oe2.org.nz'
node 'app-e.oe2.org.nz'
node 'backup-e.oe2.org.nz'
node 'mgmt-e.oe2.org.nz'

Screenshot:
<img width="450" height="838" alt="image" src="https://github.com/user-attachments/assets/6a7f94b7-5f8b-40b3-9737-dead44a5b111" />

### Step 5 – Apply Puppet Configuration

Puppet agents were executed on all four servers.

Command used:

sudo puppet agent -t

Screenshot:
[Insert Screenshot – First Puppet Run]

Testing and Validation
Test 1 – Puppet Deployment

Objective:

Verify Puppet successfully deploys resources.

Result:

Puppet created:

Log directory
Update script
Scheduled cron job

Outcome:

PASS

Screenshot:
[Insert Screenshot – Puppet Creating Resources]

Test 2 – Cron Job Verification

Command:

sudo crontab -l

Result:

0 0 */2 * * /usr/local/sbin/run_apt_update.sh

Outcome:

PASS

Screenshot:
[Insert Screenshot – Cron Job]

Test 3 – Log Directory Verification

Command:

ls -ld /var/log/system_updates

Result:

Directory successfully created.

Outcome:

PASS

Screenshot:
[Insert Screenshot – Log Directory]

Test 4 – Script Verification

Command:

sudo /usr/local/sbin/run_apt_update.sh

Result:

Script executed successfully and produced log output.

Outcome:

PASS

Screenshot:
[Insert Screenshot – Script Execution]

Test 5 – Log File Verification

Command:

sudo tail -20 /var/log/system_updates/apt-update-YYYY-MM-DD.log

Result:

Log entries confirmed update activity and execution timestamps.

Outcome:

PASS

Screenshot:
[Insert Screenshot – Log File Contents]

Test 6 – Idempotency Verification

Command:

sudo puppet agent -t

The command was executed a second time after deployment.

Result:

No additional resources were created.

The module remained in the desired state.

Outcome:

PASS

Screenshot:
[Insert Screenshot – Second Puppet Run]

Test 7 – Multi-Server Validation

Validation was performed on:

mgmt-e
app-e
db-e
backup-e

Each server contained:

Scheduled cron job
Update script
Log directory
Update log file

Outcome:

PASS

Screenshot:
[Insert Screenshot – Validation on All Servers]

Troubleshooting
Issue 1 – Puppet Cron Parameter Errors

During implementation, Puppet generated errors when unsupported cron parameters were used.

Error examples included:

weekday is not a valid weekday

and

no parameter named 'day'

Resolution:

The cron schedule was modified to use supported Puppet cron parameters.

Outcome:

Resolved successfully.

Issue 2 – Apt Lock File

During testing on app-e, the update script reported:

Could not get lock /var/lib/apt/lists/lock

Investigation identified a long-running apt-get process holding the lock.

Diagnostic commands:

ps -fp <PID>
strace -p <PID>

Resolution:

The stalled process was terminated and the update script was executed again successfully.

Outcome:

Resolved successfully.

Screenshot:
[Insert Screenshot – Apt Lock Troubleshooting]

Issue 3 – OwnCloud Database Connectivity

During Puppet execution, unrelated OwnCloud configuration tasks failed due to a database connectivity issue.

Investigation determined that MariaDB had reverted to:

bind-address = 127.0.0.1

which prevented remote connections.

Resolution:

The Puppet-managed MariaDB configuration was updated to:

bind-address = 0.0.0.0

MariaDB was restarted and connectivity was restored.

Outcome:

Resolved successfully.

Note:

This issue was unrelated to the system_updates module.

Outcomes

The system_updates Puppet module was successfully developed, deployed, and validated across all four Ubuntu 22.04 servers.

The solution achieved the following objectives:

Automated apt-get update scheduling
Centralised update logging
Successful Puppet deployment
Idempotent configuration management
Multi-server consistency
Successful validation on all target systems

All ticket requirements were met


