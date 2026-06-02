The existing monitoring environment used Nagios and Prometheus to monitor host availability, service health and performance metrics. However, no mechanism existed to detect SSH brute-force attacks against managed hosts.

The objective of this task was to develop a custom Nagios plugin capable of analysing centralised authentication logs located on the management server, identifying repeated failed SSH login attempts, aggregating failures across multiple hosts, and generating Nagios alerts which would subsequently trigger Slack notifications through the existing notification infrastructure.

## Step 1 Assess the Existing Environment
Before implementing hte plugin, the current monitoring capabilities were reviewed. 
