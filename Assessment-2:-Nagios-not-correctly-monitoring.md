### Refers to ticket: https://request.op-bit.nz/Ticket/Display.html?id=123
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/beb2e4f6-8642-4ba5-9d1f-8227f7d897a7" />

- Listed recently edited files and found a culprit (remote_hosts.broken)

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/11161391-283a-4004-9bc8-1bdd217217d4" />

- Validated config with sudo nagios4 -v /etc/nagios4/nagios.cfg and found no errors

- Found that the disk on mgmt was also being attacked

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/bef0d4ed-3a3e-4928-b002-a76bc04f9502" />

<img width="850" height="auto="image" src="https://github.com/user-attachments/assets/eee8bf5b-f973-4d22-ab0f-c8070a72dd5b" />

- Disabled the service and cleared the logs to free space

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/a204aaae-003b-442d-9ab6-5257a20778b1" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/f18e9c1d-069b-4e46-ad35-8f1d14eb737d" />

- Also found another disk bomb

- Config Cache directory was missing

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/188f18d0-1590-41f5-80c6-9faf4506b0de" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/0d61896b-5dee-4a6c-aef0-fed9f9012603" />

- Nagios monitoring correctly again
