Tasks:
1. Verify Puppet server is running and confirm the module path.

<img width="677" height="356" alt="image" src="https://github.com/user-attachments/assets/fa69e51e-e8e3-45c6-b889-d664c9060aac" />

<img width="420" height="15" alt="image" src="https://github.com/user-attachments/assets/bac0ffc1-5a9d-4cdd-b86d-2cce9f36825d" />

2. Create a Puppet module named ‘mariadb’ with the following structure:  mariadb/ manifests/ files/etc/mysql/mariadb.conf.d/

<img width="585" height="166" alt="image" src="https://github.com/user-attachments/assets/99b456f7-0602-47f9-9015-38934c3b07b4" />


3. Implement manifests to:
- Install the mariadb-server package
 - Deploy 50-server.cnf configuration file
- Ensure the mariadb service is runningcand enabled

<img width="593" height="105" alt="image" src="https://github.com/user-attachments/assets/1ab7280d-2b72-4361-bcfa-75991a0d76f3" />

<img width="826" height="104" alt="image" src="https://github.com/user-attachments/assets/b4e728a5-2c13-4b32-b629-c4dca2f712b0" />

<img width="522" height="209" alt="image" src="https://github.com/user-attachments/assets/1eb8938a-7b3b-4030-aa07-91fa64c81eaf" />

-mariadb service running 
<img width="564" height="84" alt="image" src="https://github.com/user-attachments/assets/4438c82e-709a-4838-b57d-d2694feed08b" />


4. Add the mariadb module to db-x in site.pp.

<img width="197" height="81" alt="image" src="https://github.com/user-attachments/assets/72daa007-b954-49c2-a447-18b0eaef67ed" />

5. Run the Puppet agent on db-x and verify the catalog applies successfully.

<img width="560" height="330" alt="image" src="https://github.com/user-attachments/assets/5efb0a56-9734-4645-acdc-bb713a00f5aa" />

6. Run the agent again and confirm no changes (idempotency).

<img width="544" height="217" alt="image" src="https://github.com/user-attachments/assets/0069da21-e7f5-4f3b-bda5-9d329c8bf94a" />


7. Stop the MariaDB service manually and run the agent again to confirm Puppet restores it.

<img width="557" height="378" alt="image" src="https://github.com/user-attachments/assets/fa683834-c503-4eb0-992f-ddda359ac95a" />


8.Mariadb connection established

<img width="562" height="979" alt="image" src="https://github.com/user-attachments/assets/db03ea7f-e5ea-4ca0-961d-863454170eda" />
