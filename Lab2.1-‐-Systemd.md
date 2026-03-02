1. What is PID 1? List three services you can see in the tree that are direct or indirect children of systemd. What does this tell you about how Linux manages running processes?

In every modern Linux distribution, PID 1[systemd] is the very first process started by the kernel during boot. It becomes the root of all other processes on the system.
Three services:
* Cron(804)
* sshd(1112)
* polkitd(757)

> Linux organizes the programs in the parent-child hierarchy and the PID 1 is the root of everything and the systemd manages the starting and the ending of the service and also manages the service dependencies and system resources across the services.

2.1. How many service unit files are installed on your server?

2.2. Look at ssh.service. What does the After=directive do? What unit does ssh depend on?

2.3. What is the difference between enabled, disabled and static in the unit file listing?