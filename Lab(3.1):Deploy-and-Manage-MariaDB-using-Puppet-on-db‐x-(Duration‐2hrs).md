Tasks:
1. Verify Puppet server is running and confirm the module path.
2. Create a Puppet module named ‘mariadb’ with the following structure:  mariadb/ manifests/ files/etc/mysql/mariadb.conf.d/
3. Implement manifests to:
- Install the mariadb-server package
 - Deploy 50-server.cnf configuration file
- Ensure the mariadb service is runningcand enabled
4. Add the mariadb module to db-x in site.pp.
5. Run the Puppet agent on db-x and verify the catalog applies successfully.
6. Run the agent again and confirm no changes (idempotency).
7. Stop the MariaDB service manually and run the agent again to confirm Puppet restores it.