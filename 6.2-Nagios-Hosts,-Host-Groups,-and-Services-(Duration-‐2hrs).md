# Tasks:
## 1. Verify existing hosts
# On db-x: find the device providing the root filesystem
<img width="365" height="51" alt="image" src="https://github.com/user-attachments/assets/b3b1404e-add8-44c3-9b2e-ce5473100965" />
# Now show all mounted filesystems:
<img width="519" height="176" alt="image" src="https://github.com/user-attachments/assets/ac28a292-bcbf-4506-8e3e-878074228d0b" />



## 2. Add all hosts (refactor with defined type)


## 3. Create host groups (SSH, DB, MGMT)


## 4. Pre-test plugins (check_ssh, check_tcp, check_http, check_mysql)


## 5. Define services (SSH, MariaDB, HTTPS)


## 6. Apply Puppet and validate config


## 7. Check Nagios dashboard



# Deliverables:
monitored_host.pp
- config.pp
- ppt_hosts.cfg, ppt_hostgroups.cfg, ppt_services.cfg
- nagios4 validation output
- Plugin test outputs
- Dashboard screenshots
- Answers to lab questions
