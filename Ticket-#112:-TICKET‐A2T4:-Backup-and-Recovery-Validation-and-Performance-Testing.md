## Original RPO & RTO targets
****Host config (/etc):****
- RPO: 6hr
- RTO: 30min

****Owncloud (/var/www/owncloud):**** 
- RPO: 6hr
- RTO: 30 min

****Mariadb****


## Host Configuration (etc/puppet)
### Scope:

### Pre-Conditions
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/b5c0df96-7e1a-4b87-8984-3f22f2cdf672" />


<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/92ae2bd1-87e6-4911-941d-e92ca06191e9" />


### Inject failure:
Failure is assumed, not executed.
No real system disruption is actually performed to preserve /etc.
### Detect

### Recover
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/be153391-44af-428f-854d-09a744cfa8ff" />
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/be153391-44af-428f-854d-09a744cfa8ff" />

- T-start: 2:50PM 02/06/26
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/f636a978-cdbd-4e6d-812f-b3fac5c395c1" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/0cc34aee-d156-45ce-abc0-e2f28c00cafc" />



<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/fa1233cd-384e-41b9-b9a9-b7f41e719462" />



T.done= 4:47PM

### Measure


## nagios

### Scope:

### Pre-Conditions
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/2e245865-d706-4a25-815d-e9c4ad65ed10" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/405596f5-6483-4a65-b9a8-b56ef47aee7b" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/a2e37152-fdb3-4c74-9e57-9dbbe8006d42" />

- Age of latest backup: 17hrs

### Inject failure:
Failure is assumed, not executed.
No real system disruption is actually performed to preserve /etc.

### Detect
- T_detect: 4:54 PM 03/06
### Recover
- T_start: 4:56PM

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/42ea4a7a-269a-4e27-931f-bf9413fe6b4c" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/ef4b7ba6-e294-49b4-ae06-03cb9d825f99" />

T_done: 5:29PM

### Measure
RPO: 17hrs 54mins
RTO: 33mins


## Mariadb:
### Scope:

### Pre-Conditions
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/49449c5a-f53b-4a79-abae-f82d2a9452ee" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/66973917-a257-472b-9bb9-b8dba16c951d" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/29bf1510-bd32-418d-bc67-a3169a7092b9" />


### Inject failure:

### Detect

### Recover
T_start: 6:00PM

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/393ad4ec-3381-45f6-bdc5-7289fa86160f" />

T_end: 6:29PM
### Finding:

The MariaDB backup is a full server-level dump including system schemas, not a service-specific database export.

- Impact:

Cannot directly validate application-level recovery (restore_test remains empty when restored at schema level).

- Risk:

Increased recovery complexity and unclear service-level RTO measurement.



## Owncloud user data:
### Scope:

### Pre-Conditions
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/2651c960-a7f2-4fda-a2eb-db2fefd23867" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/0c042ddf-2634-4e87-bd74-0bb1e6effddc" />

### Inject failure:
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/c3d55fd7-a7df-4b3d-8aff-d4f0dee8520f" />

### Detect
T_detect: 8:13PM

### Recover
T_start: 8:16PM
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/9a96ac98-6be7-40f5-9be2-67cac12cd5eb" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/ebf388e7-9e17-4728-b3d2-f806418660a4" />

T_done: 8:32PM

### Measure
- RPO: 13hrs
-  RTO: 22mins


