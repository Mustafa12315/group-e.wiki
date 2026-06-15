### Refers to ticket: https://request.op-bit.nz/Ticket/Display.html?id=122
- First thing I found was our disk space was full
<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/d9b6252b-9d94-4b62-93fc-37b2bb4cc337" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/3eb480c3-99f9-42e1-a23e-b596f3814d5f" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/caea88f3-8bf4-4b61-9856-5b1e15388423" />

- Located the culprit

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/cf7aa049-7eaf-4d8b-bda7-9344d63d799b" />

### Apache problem

- Looked through the error logs and found that apache2 was being restarted every 10 seconds
- After investigating I found that no one had permissions to /var/www/owncloud/config/config.php
- I found that the file had been set with an immutable flag that I couldn't remove with chattr -i /var/www/owncloud/config/config.php

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/7838c4b5-ba37-49a9-8212-47e5a8ca1100" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/ea47bb93-4b6a-444e-9345-855a699f0d45" />

<img width="850" height="auto" alt="image" src="https://github.com/user-attachments/assets/70f21097-6b6f-487c-8cf5-ba67c2e18748" />

- Owncloud back up and running after the fix