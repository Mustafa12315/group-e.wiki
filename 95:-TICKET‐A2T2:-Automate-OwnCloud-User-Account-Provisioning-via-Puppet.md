Refers to ticket: https://request.op-bit.nz/Ticket/Display.html?id=95&results=4fbac27d1e785a99d5dd12bf576804c0

### Create users script:
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/112cc03c-200f-4c8f-9f64-305e2b8e8598" />

### user_list.csv.erb
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/57b5b906-9eaa-4ba9-85ff-4ceff80b6b3d" />





### Puppet module (init.pp and config.pp)
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/1cf63595-9cf7-478f-9863-ecf2095297c7" />

- init.pp
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/a4f39587-ad32-41b4-a03b-8a6752958760" />

### Validation evidence

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/845dfba9-9dfc-467e-937d-621e462b4fcb" />

<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/dccaa64e-bf01-4f1b-80fc-588eaab0aa1b" />


- User 20 logged in:
<img width="550" height="auto" alt="image" src="https://github.com/user-attachments/assets/5f9a77c1-9c09-4e55-b701-344c4b68c754" />

### How it works
- From app-e run: sudo puppet agent -t
1. ERB Template (user_list.csv.erb)
Rendered by Puppet on first run. Generates a policy-compliant password for each user (2 uppercase + 4 lowercase + 4 digits, shuffled). Passwords are preserved on subsequent runs by reading the existing CSV — only new users get new passwords.

2. config.pp
Deploys the shell script, creates the CSV (replace => false so it is never overwritten), and runs the script only if ocuser20 does not already exist (unless guard). Also ensures the password expiry policy is configured.

3. create_oc_users.sh
Reads the CSV and for each user: creates the account via occ user:add with the password passed via OC_PASS environment variable, then calls occ user:expire-password to force a password change on first login.

