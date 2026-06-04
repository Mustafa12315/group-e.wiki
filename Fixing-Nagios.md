Refers to ticket: https://request.op-bit.nz/Ticket/Display.html?id=118&results=535be7d4e3d94c78b448be53a8a7d4d4

- Author: Hugo Smith
- Date discovered: 9:50AM 04/06/2026 
- Date resolved


## Problem
Logged in to the server to find that the nagios service was down and couldn't be recovered by applying puppet config.

## Diagnosis
- First issue I found was that the hosts addresses in /etc/hosts had been commented out
<img width="523" height="232" alt="image" src="https://github.com/user-attachments/assets/5c05f3b4-5fbf-4ad6-bb37-c2b4689bcc8e" />
<img width="726" height="767" alt="image" src="https://github.com/user-attachments/assets/614eccd4-3252-416c-9475-2f3f84521700" />

- Confirmed apache2 is failing due to syntax error in /etc/apache2/apache2.conf

<img width="684" height="169" alt="image" src="https://github.com/user-attachments/assets/407f9264-0dcd-4180-966f-5eda04fd461f" />

- Located error here: 'InvalidDirective

<img width="613" height="196" alt="image" src="https://github.com/user-attachments/assets/35d045f2-59bd-474f-8d4c-ecb71ac17201" />

- Figured out that the remote_hosts.cfg file was created around a very similar time to when nagios stopped working so I moved it 

<img width="1026" height="380" alt="image" src="https://github.com/user-attachments/assets/6412c6e5-5874-4252-b390-03d49a95fef5" />

- Can now login to nagios but can't view services 

<img width="724" height="154" alt="image" src="https://github.com/user-attachments/assets/403ebbac-ac97-403e-b0ac-a864b9e07ef5" />

- Found a permissions issue on the CGI file when checking the logs and had to give execute permission to /usr/lib/cgi-bin/nagios4/status.cgi

<img width="1005" height="993" alt="image" src="https://github.com/user-attachments/assets/a130f9a5-2683-42c4-926b-4c19b693ecff" />

- Nagios back up and functioning normally
