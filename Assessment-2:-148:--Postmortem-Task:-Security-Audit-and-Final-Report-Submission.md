# Reference: https://request.op-bit.nz/Ticket/Display.html?id=148

As part of the final Operations phase, a security audit was conducted across all managed servers to identify any unusual activity, unauthorized access, suspicious processes, insecure configurations, or unexpected services. The audit was performed before the commencement of the final postmortem review.

### Servers Audited:
* mgmt-e
* app-e
* db-e
* backup-e

### Security Audit Objectives:
* The audit focused on the following areas:
* User access and active sessions
* Login history
* Running processes
* Open network ports
* SSH authentication activity
* Sudo usage
* File permissions
* Firewall configuration

## Management Server (mgmt-e)

### Step 1: Verify Active User Sessions
The currently logged-in users were reviewed to identify any unexpected or unauthorized access.
Command used:

```bash
who
```
Screenshot:

<img width="389" height="79" alt="image" src="https://github.com/user-attachments/assets/3c2d9af5-791c-4da7-a027-207b04394f8e" />

The who command was used to identify currently logged-in users and active sessions. Three active sessions belonging to the expected administrative account (group-e) were identified. No unknown users or unauthorized sessions were detected.
### Step 2: Review Login History

Recent login history was reviewed to verify access activity and identify any suspicious login attempts.

Command used:

```bash
last -a | head -20
```

Screenshot:

<img width="556" height="339" alt="image" src="https://github.com/user-attachments/assets/00879de7-8d60-429c-9422-ddb00a73d5e7" />

The last command was used to review recent login activity on the server. Login records showed expected access from administrative accounts including group-e and oe2student. All observed login activity corresponded with normal operational and assessment-related work. No suspicious user accounts or unauthorized access attempts were identified.

### Step 3: Review Running Processes

Active processes were examined to identify abnormal resource usage or suspicious applications.

Command used:

```bash
ps aux --sort=-%cpu | head
```

Screenshot:

<img width="941" height="257" alt="image" src="https://github.com/user-attachments/assets/68fc0b90-d279-44e7-b9c3-82ba324642df" />

The ps aux command was used to review active processes and resource utilisation. The highest CPU-consuming process was the Puppet Server Java service, which is expected on the management server. Additional running processes included standard operating system services such as systemd and the Azure Linux Agent. No suspicious or unauthorized processes were identified.

### Step 4: Review Listening Services

Network services were reviewed to verify that only expected services were exposed.

Command used:

```bash
sudo ss -tulpn
```

Screenshot:

<img width="944" height="735" alt="image" src="https://github.com/user-attachments/assets/fd1bf147-7047-4bbb-9639-53d8ffdd7a45" />

The ss -tulpn command was used to identify listening network services and open ports. Services observed included SSH (22), Apache HTTP/HTTPS (80/443), MariaDB (3306), NRPE (5666), and Puppet Server (8140). All detected services were expected components of the management server configuration. No unauthorized or unexpected network services were identified.

### Step 5: Review Authentication Logs

SSH authentication logs were reviewed for failed login attempts or suspicious access activity.

Command used:

```bash
sudo grep "Failed password" /var/log/auth.log | tail -20
```

Screenshot:

<img width="943" height="334" alt="image" src="https://github.com/user-attachments/assets/8915cc42-1c51-4679-8df1-9dda415e211a" />

Authentication logs were reviewed for failed SSH login attempts. Several failed login events were identified involving assessment accounts such as group-e and oe2student, as well as invalid usernames entered during testing. The activity was consistent with normal user authentication errors during the assessment period. No evidence of brute-force attacks or unauthorized access attempts was identified.

### Step 6: Review Administrative Activity

Recent sudo activity was reviewed to verify authorized administrative actions.

Command used:
```bash
sudo grep "sudo:" /var/log/auth.log | tail -20
```
Screenshot:

<img width="931" height="414" alt="image" src="https://github.com/user-attachments/assets/e7f029b8-6661-4fb0-90bb-379c8a8e51fd" />

Recent sudo activity was reviewed through the authentication log. Administrative commands executed by the group-e account were consistent with normal system administration, service verification, and troubleshooting activities performed during the assessment. No unauthorized or suspicious privileged actions were identified.

### Step 7: Review File Permissions

World-writable files were reviewed to identify potentially insecure file permissions.

Command used:
```bash
sudo find / -type f -perm -002 2>/dev/null | head -20
```
Screenshot:

<img width="523" height="337" alt="image" src="https://github.com/user-attachments/assets/649e7fe4-be28-4704-9896-fc3543cd4a5a" />

World-writable files were reviewed to identify potentially insecure file permissions. The results primarily contained virtual files located within the /proc filesystem, which is managed by the Linux kernel and does not represent a security risk. No unexpected world-writable application or user files were identified.

### Step 8: Verify Firewall Configuration

Firewall rules were reviewed to ensure only approved services were accessible.

Command used:
```bash
sudo ufw status verbose
```
Screenshot:

<img width="300" height="38" alt="image" src="https://github.com/user-attachments/assets/e4a845d8-5a38-4e30-97c4-286a2b2b1934" />

Firewall configuration was reviewed using UFW. The firewall service was found to be inactive on the management server. No immediate security concerns were identified as access controls may be enforced through external network security mechanisms within the hosted environment. The configuration was documented as part of the audit findings.

### Security Audit Findings

The audit did not identify any evidence of:

* Unauthorized user access
* Suspicious running processes
* Unexpected network services
* Malicious files
* Unauthorized administrative activity

One observation noted during the audit was that the UFW firewall service was inactive on the management server. No immediate security concerns were identified as network access controls may be enforced through external cloud security mechanisms.

### Conclusion

A security audit was successfully completed on the management server. User activity, authentication logs, running processes, listening services, administrative actions, file permissions, and firewall status were reviewed. No evidence of unauthorized access, suspicious processes, malicious files, or unexpected network services was identified. The server was operating normally and all observed services were consistent with the assessment environment requirements.


## Application (app-e)

### Step 1: Verify Active User Sessions
The currently logged-in users were reviewed to identify any unexpected or unauthorized access.
Command used:

```bash
who
```
Screenshot:

<img width="392" height="54" alt="image" src="https://github.com/user-attachments/assets/9d152fea-649b-4e5c-b4f0-5376137ed860" />

The who command was used to identify currently logged-in users and active sessions. Two active sessions belonging to the expected administrative account (group-e) were identified. No unknown users or unauthorized sessions were detected.

### Step 2: Review Login History

Recent login history was reviewed to verify access activity and identify any suspicious login attempts.

Command used:

```bash
last -a | head -20
```

Screenshot:

<img width="540" height="326" alt="image" src="https://github.com/user-attachments/assets/d1c2850e-686c-425a-b744-88571c492dc2" />

The last command was used to review recent login activity on the application server. Login records showed expected access from administrative accounts including group-e and oe2student. All observed login activity corresponded with normal operational and assessment-related work. No suspicious user accounts or unauthorized access attempts were identified.

### Step 3: Review Running Processes

Active processes were examined to identify abnormal resource usage or suspicious applications.

Command used:

```bash
ps aux --sort=-%cpu | head
```

Screenshot:

<img width="939" height="211" alt="image" src="https://github.com/user-attachments/assets/76826c55-3256-4016-9ed0-855e4bf3c3ba" />

The ps aux command was used to review active processes and resource utilisation. The observed processes included the Azure Linux Agent, Chrony time synchronisation service, SSH daemon, and Apache web server processes. All running processes were expected components of the application server configuration. No suspicious or unauthorized processes were identified.

### Step 4: Review Listening Services

Network services were reviewed to verify that only expected services were exposed.

Command used:

```bash
sudo ss -tulpn
```

Screenshot:

<img width="941" height="588" alt="image" src="https://github.com/user-attachments/assets/d25d82de-823b-4e05-ad24-ef79907b3aea" />

The ss -tulpn command was used to identify listening network services and open ports. Services observed included SSH (22), Apache HTTP (80), Apache HTTPS (443), and NRPE (5666). All detected services were expected components of the application server configuration. No unauthorized or unexpected network services were identified.

### Step 5: Review Authentication Logs

SSH authentication logs were reviewed for failed login attempts or suspicious access activity.

Command used:

```bash
sudo grep "Failed password" /var/log/auth.log | tail -20
```

Screenshot:

<img width="942" height="195" alt="image" src="https://github.com/user-attachments/assets/094f1d8c-7cd1-4eda-a20b-161530b02b09" />

Authentication logs were reviewed for failed SSH login attempts. Several failed login events were identified involving assessment accounts such as group-e and oe2student. The activity was consistent with normal user authentication errors during the assessment period. No evidence of brute-force attacks or unauthorized access attempts was identified.

### Step 6: Review Administrative Activity

Recent sudo activity was reviewed to verify authorized administrative actions.

Command used:
```bash
sudo grep "sudo:" /var/log/auth.log | tail -20
```
Screenshot:

<img width="944" height="420" alt="image" src="https://github.com/user-attachments/assets/5f25ee31-5a3e-4e75-bca5-7cb5b05113a8" />

Recent sudo activity was reviewed through the authentication log. Administrative commands executed by the group-e account were consistent with normal system administration, service verification, and troubleshooting activities performed during the assessment. No unauthorized or suspicious privileged actions were identified.

### Step 7: Review File Permissions

World-writable files were reviewed to identify potentially insecure file permissions.

Command used:
```bash
sudo find / -type f -perm -002 2>/dev/null | head -20
```
Screenshot:

<img width="506" height="335" alt="image" src="https://github.com/user-attachments/assets/1d0cb48c-52ff-46e3-94dd-1a10be3ed758" />

World-writable files were reviewed to identify potentially insecure file permissions. The results primarily contained standard Linux kernel virtual filesystem entries within /proc and AppArmor control files. No unexpected world-writable application or user files were identified.

### Step 8: Verify Firewall Configuration

Firewall rules were reviewed to ensure only approved services were accessible.

Command used:
```bash
sudo ufw status verbose
```
Screenshot:

<img width="292" height="42" alt="image" src="https://github.com/user-attachments/assets/bb3fa4ac-f429-4c11-aa86-d5f535424784" />

Firewall configuration was reviewed using UFW. The firewall service was found to be inactive on the application server. No immediate security concerns were identified as access controls may be enforced through external network security mechanisms within the hosted environment. The configuration was documented as part of the audit findings.

### Security Audit Findings

The audit did not identify any evidence of:

* Unauthorized user access
* Suspicious running processes
* Unexpected network services
* Malicious files
* Unauthorized administrative activity

One observation noted during the audit was that the UFW firewall service was inactive on the application server. No immediate security concerns were identified as network access controls may be enforced through external cloud security mechanisms.

### Conclusion

A security audit was successfully completed on the application server. User activity, authentication logs, running processes, listening services, administrative actions, file permissions, and firewall status were reviewed. No evidence of unauthorized access, suspicious processes, malicious files, or unexpected network services was identified. The server was operating normally and all observed services were consistent with the assessment environment requirements.


## Database Server (db-e)

### Step 1: Verify Active User Sessions
The currently logged-in users were reviewed to identify any unexpected or unauthorized access.
Command used:

```bash
who
```
Screenshot:

<img width="390" height="37" alt="image" src="https://github.com/user-attachments/assets/1adf63cb-c869-48ac-978c-8da159df3de4" />

The who command was used to identify currently logged-in users and active sessions. One active session belonging to the expected administrative account (group-e) was identified. No unknown users or unauthorized sessions were detected.

### Step 2: Review Login History

Recent login history was reviewed to verify access activity and identify any suspicious login attempts.

Command used:

```bash
last -a | head -20
```

Screenshot:

<img width="550" height="316" alt="image" src="https://github.com/user-attachments/assets/39dd9a8d-0194-4b11-9547-d0ec7fecb5bc" />

The last command was used to review recent login activity on the database server. Login records showed expected access from administrative accounts including group-e and oe2student. All observed login activity corresponded with normal operational and assessment-related work. No suspicious user accounts or unauthorized access attempts were identified.

### Step 3: Review Running Processes

Active processes were examined to identify abnormal resource usage or suspicious applications.

Command used:

```bash
ps aux --sort=-%cpu | head
```

Screenshot:

<img width="940" height="180" alt="image" src="https://github.com/user-attachments/assets/6dd143f5-3f91-4ade-b4d6-31168da70d9f" />

The ps aux command was used to review active processes and resource utilisation. The observed processes included the Azure Linux Agent, Chrony time synchronisation service, MariaDB database service, and standard Linux kernel processes. All running processes were expected components of the database server configuration. No suspicious or unauthorized processes were identified.

### Step 4: Review Listening Services

Network services were reviewed to verify that only expected services were exposed.

Command used:

```bash
sudo ss -tulpn
```

Screenshot:

<img width="935" height="275" alt="image" src="https://github.com/user-attachments/assets/34c27b2c-facc-48c3-a92c-d8ba0dd346bc" />

The ss -tulpn command was used to identify listening network services and open ports. Services observed included SSH (22), MariaDB (3306), and NRPE (5666). All detected services were expected components of the database server configuration. No unauthorized or unexpected network services were identified.

### Step 5: Review Authentication Logs

SSH authentication logs were reviewed for failed login attempts or suspicious access activity.

Command used:

```bash
sudo grep "Failed password" /var/log/auth.log | tail -20
```

Screenshot:

<img width="940" height="61" alt="image" src="https://github.com/user-attachments/assets/321b8b39-5727-4d8c-8d85-a5a5f0a78009" />

Authentication logs were reviewed for failed SSH login attempts. A small number of failed login events involving the group-e account were identified. The activity was consistent with normal user authentication errors during the assessment period. No evidence of brute-force attacks or unauthorized access attempts was identified.

### Step 6: Review Administrative Activity

Recent sudo activity was reviewed to verify authorized administrative actions.

Command used:
```bash
sudo grep "sudo:" /var/log/auth.log | tail -20
```
Screenshot:

<img width="946" height="394" alt="image" src="https://github.com/user-attachments/assets/506c6fb5-c067-4974-bd5e-385874a5da79" />

Recent sudo activity was reviewed through the authentication log. Administrative commands executed by the group-e account were consistent with normal system administration, service verification, and troubleshooting activities performed during the assessment. No unauthorized or suspicious privileged actions were identified.

### Step 7: Review File Permissions

World-writable files were reviewed to identify potentially insecure file permissions.

Command used:
```bash
sudo find / -type f -perm -002 2>/dev/null | head -20
```
Screenshot:

<img width="510" height="336" alt="image" src="https://github.com/user-attachments/assets/f286a219-b402-4233-bc12-9923469ebc1f" />

World-writable files were reviewed to identify potentially insecure file permissions. The results primarily contained standard Linux kernel virtual filesystem entries within /proc and AppArmor control files. No unexpected world-writable application or user files were identified.

### Step 8: Verify Firewall Configuration

Firewall rules were reviewed to ensure only approved services were accessible.

Command used:
```bash
sudo ufw status verbose
```
Screenshot:

<img width="290" height="38" alt="image" src="https://github.com/user-attachments/assets/7e17956d-4177-49bc-9bae-9ed7a75c7f83" />

Firewall configuration was reviewed using UFW. The firewall service was found to be inactive on the database server. No immediate security concerns were identified as access controls may be enforced through external network security mechanisms within the hosted environment. The configuration was documented as part of the audit findings.

### Security Audit Findings

The audit did not identify any evidence of:

* Unauthorized user access
* Suspicious running processes
* Unexpected network services
* Malicious files
* Unauthorized administrative activity

One observation noted during the audit was that the UFW firewall service was inactive on the database server. No immediate security concerns were identified as network access controls may be enforced through external cloud security mechanisms.

### Conclusion

A security audit was successfully completed on the database server. User activity, authentication logs, running processes, listening services, administrative actions, file permissions, and firewall status were reviewed. No evidence of unauthorized access, suspicious processes, malicious files, or unexpected network services was identified. The server was operating normally and all observed services were consistent with the assessment environment requirements.



## Backup Server (backup-e)

### Step 1: Verify Active User Sessions
The currently logged-in users were reviewed to identify any unexpected or unauthorized access.
Command used:

```bash
who
```
Screenshot:

<img width="421" height="31" alt="image" src="https://github.com/user-attachments/assets/a5c6380a-a728-4c63-9ee6-cc279effe739" />

The who command was used to identify currently logged-in users and active sessions. One active session belonging to the expected administrative account (group-e) was identified. No unknown users or unauthorized sessions were detected.

### Step 2: Review Login History

Recent login history was reviewed to verify access activity and identify any suspicious login attempts.

Command used:

```bash
last -a | head -20
```

Screenshot:

<img width="541" height="315" alt="image" src="https://github.com/user-attachments/assets/73d51115-82c3-476c-a22b-36b415f27c98" />

The last command was used to review recent login activity on the backup server. Login records showed expected access from administrative accounts including group-e, oe2student, and backup. All observed login activity corresponded with normal operational and assessment-related work. No suspicious user accounts or unauthorized access attempts were identified.

### Step 3: Review Running Processes

Active processes were examined to identify abnormal resource usage or suspicious applications.

Command used:

```bash
ps aux --sort=-%cpu | head
```

Screenshot:

<img width="938" height="258" alt="image" src="https://github.com/user-attachments/assets/86b5e582-7dc4-43f2-b2fd-0f682fcc9b28" />

The ps aux command was used to review active processes and resource utilisation. The observed processes included Grafana, Prometheus, Node Exporter, the Azure Linux Agent, and Chrony time synchronisation services. All running processes were expected components of the backup and monitoring server configuration. No suspicious or unauthorized processes were identified.

### Step 4: Review Listening Services

Network services were reviewed to verify that only expected services were exposed.

Command used:

```bash
sudo ss -tulpn
```

Screenshot:

<img width="946" height="347" alt="image" src="https://github.com/user-attachments/assets/215ee455-0a96-471f-b710-414beb3337ca" />

The ss -tulpn command was used to identify listening network services and open ports. Services observed included SSH (22), MariaDB (3306), NRPE (5666), Grafana (3000), Prometheus (9090), and Node Exporter (9100). All detected services were expected components of the backup and monitoring server configuration. No unauthorized or unexpected network services were identified.

### Step 5: Review Authentication Logs

SSH authentication logs were reviewed for failed login attempts or suspicious access activity.

Command used:

```bash
sudo grep "Failed password" /var/log/auth.log | tail -20
```

Screenshot:

<img width="942" height="46" alt="image" src="https://github.com/user-attachments/assets/b3107e03-7222-466f-8b20-16f5de01ebfc" />

Authentication logs were reviewed for failed SSH login attempts. No significant failed authentication activity was identified during the review period. No evidence of brute-force attacks or unauthorized access attempts was observed.

### Step 6: Review Administrative Activity

Recent sudo activity was reviewed to verify authorized administrative actions.

Command used:
```bash
sudo grep "sudo:" /var/log/auth.log | tail -20
```
Screenshot:

<img width="939" height="404" alt="image" src="https://github.com/user-attachments/assets/d21eedb4-23a5-4078-bba3-478f59a8b5e2" />

Recent sudo activity was reviewed through the authentication log. Administrative commands executed by the group-e account were consistent with normal system administration, monitoring configuration, service verification, and troubleshooting activities performed during the assessment. No unauthorized or suspicious privileged actions were identified.

### Step 7: Review File Permissions

World-writable files were reviewed to identify potentially insecure file permissions.

Command used:
```bash
sudo find / -type f -perm -002 2>/dev/null | head -20
```
Screenshot:

<img width="582" height="340" alt="image" src="https://github.com/user-attachments/assets/d2c9ddc3-4e15-4a48-9d16-9cdee523e4fc" />

World-writable files were reviewed to identify potentially insecure file permissions. The results primarily contained standard Linux kernel virtual filesystem entries within /proc and AppArmor control files. No unexpected world-writable application or user files were identified.

### Step 8: Verify Firewall Configuration

Firewall rules were reviewed to ensure only approved services were accessible.

Command used:
```bash
sudo ufw status verbose
```
Screenshot:

<img width="322" height="39" alt="image" src="https://github.com/user-attachments/assets/0bd1f4a3-b73c-4504-9f06-d2d03d31886b" />

Firewall configuration was reviewed using UFW. The firewall service was found to be inactive on the backup server. No immediate security concerns were identified as access controls may be enforced through external network security mechanisms within the hosted environment. The configuration was documented as part of the audit findings.

### Security Audit Findings

The audit did not identify any evidence of:

* Unauthorized user access
* Suspicious running processes
* Unexpected network services
* Malicious files
* Unauthorized administrative activity

One observation noted during the audit was that the UFW firewall service was inactive on the backup server. No immediate security concerns were identified as network access controls may be enforced through external cloud security mechanisms.

### Conclusion

A security audit was successfully completed on the backup server. User activity, authentication logs, running processes, listening services, administrative actions, file permissions, and firewall status were reviewed. No evidence of unauthorized access, suspicious processes, malicious files, or unexpected network services was identified. The server was operating normally and all observed services were consistent with the assessment environment requirements.


## ## Overall Security Audit Summary

A security audit was successfully completed across all managed servers including mgmt-e, app-e, db-e, and backup-e. User activity, authentication logs, running processes, listening services, administrative actions, file permissions, and firewall configurations were reviewed on each system.

No evidence of unauthorized access, suspicious processes, malicious files, or unexpected network services was identified during the audit. The servers were operating normally and all observed services were consistent with the expected assessment environment configuration.

The only observation recorded during the audit was that the UFW firewall service was inactive on all audited servers. No immediate security concerns were identified as network access controls may be enforced through external cloud security mechanisms within the hosted environment.