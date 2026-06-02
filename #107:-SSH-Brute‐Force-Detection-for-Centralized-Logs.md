The existing monitoring environment used Nagios and Prometheus to monitor host availability, service health and performance metrics. However, no mechanism existed to detect SSH brute-force attacks against managed hosts.

The objective of this task was to develop a custom Nagios plugin capable of analysing centralised authentication logs located on the management server, identifying repeated failed SSH login attempts, aggregating failures across multiple hosts, and generating Nagios alerts which would subsequently trigger Slack notifications through the existing notification infrastructure.

## Step 1: Assess the Existing Environment
### Nagios Dashboard Overview
Before implementing the plugin, the current monitoring capabilities were reviewed. 
<img width="1886" height="891" alt="image" src="https://github.com/user-attachments/assets/f1648195-5710-4cc5-a1cf-2bc573955ae7" />
The Nagios dashboard shows that all monitored hosts and services are currently operating normally. The environment monitors:
* CPU Load
* Disk Space
* Logged-In Users
* Process Count
* SSH Service Availability
* HTTP Service
* MariaDB Service
This shows that Nagios monitors infrastructure availability and service health. However,  with that being said, Nagios also demonstrates the identified security monitoring gap because Nagios only verifies that SSH services are running and reachable. It does not analyse authentication logs or detect repeated failed login attempts from malicious source IP addresses. As a result, SSH brute-force attacks could occur without generating any alerts, creating a security visibility issue identified during the security audit.

### Verification of syslog service
<img width="1093" height="324" alt="image" src="https://github.com/user-attachments/assets/147b1125-c40d-401a-a4b8-6912cc2d8c7a" />
The Rsyslog was verified on the management server. The service was found to be active and running successfully.
The syslog service is responsible for collecting and processing logs from managed systems. Verifying its operation was important because the proposed SSH brute-force detection plugin relies on centralized authentication logs for analysis.

### Verification of Nagios services
<img width="1028" height="170" alt="image" src="https://github.com/user-attachments/assets/8ce16071-51e0-4328-878a-cd18cfab6eae" />
The Nagios monitoring infrastructure was verified by checking the status of Nagios and it was confirmed that the monitoring platform was fully operational and capable of supporting the deployment of a custom SSH brute-force detection.

## Step 2: Verify Centralised Authentication Logging
Before developing the SSH brute-force detection plugin, the centralised logging infrastructure was verified to ensure that authentication and system logs from all managed hosts were being successfully collected on the management server. Since the proposed solution relies on analysing centralised authentication logs, confirming the availability of these logs was an essential prerequisite.

### Verification of Centralised Log Repository

<img width="1869" height="266" alt="image" src="https://github.com/user-attachments/assets/77ac7158-b9b7-48d4-b159-8f9b4d2d5287" />
The centralised logging directory was inspected on the management server to verify that logs from all managed systems were being collected successfully.
The output confirmed the presence of separate directories for each monitored host:

``
/var/log/remote/app-e
/var/log/remote/backup-e
/var/log/remote/db-e
``
 And along with these giving some attention to the output we can see it has given us some SSH-related log because the brute-force detection plugin will analyse authentication failures recorded by the SSH daemon.
The following SSH auth files were identified:
``
/var/log/remote/app-e/sshd.log
/var/log/remote/backup-e/sshd.log
/var/log/remote/db-e/sshd.log
``
These log files contain SSH authentication activity generated on each managed host and provide the primary data source required for detecting brute-force attacks.
