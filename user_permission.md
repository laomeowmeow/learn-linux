[Back to README.md](README.md)

# Users and Permission
Linux is a multi-user system where every account, background service, and running process has an identity, and file permissions decide who can read, change, or run what

## User & Group
* **root (superuser):** The unrestricted admin account (prompt: #). Best practice is to stay on a standard account and elevate with sudo only when needed
* **Regular users:** Standard interactive accounts (prompt: $), scoped primarily to their home directory and authorized binaries
* **System users:** Non-interactive accounts dedicated to daemons and services (e.g., web servers, databases) to isolate blast radius if a service is compromised
* **Groups:** Named collections of users used to manage shared permissions cleanly

### Common command to identify current identity
| Command | Purpose |
| --- | --- |
| whoami | Explain before in basic commands - Prints the effective username of the currently active user in current terminal session |
| id | Displays a user's numeric User ID (UID), primary Group ID (GID), and all supplementary group memberships. |
| groups | Displays the names of all groups a user belongs to (collections of user accounts that share common access permissions). |
| sudo adduser | Create a new user |
| | |

### Playground with identity command

### Use command: group
```
username@computer-name:~$ Group
Output:
group_name adm cdrom sudo dip plugdev users
```

### Use command: whoami and id
```
# Who is the current user? 
# Seeing a `$` at the end of your prompt confirms you are logged in as a regular
username@computer-name:~$ whoami

# Output:
<your username>

# Read your id
username@computer-name:~$ id

# Output:
uid=1000(username) gid=1000(username) groups=1000(group_name),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users)
```

### Explanation on id and name

| ID & Name	| What access it gives you |
| --- | --- |
| 1000(group_name) | Your personal primary group (usually matches your username) |
| 4(adm) | System Logs: Lets you read system log files inside /var/log (like syslog or auth.log) without needing sudo |
| 24(cdrom) | Optical Drives: Grants direct access to CD/DVD drives if attached |
| 27(sudo) | Administrator Privileges: Allows you to run commands as root by typing sudo before a command |
| 30(dip) | Dial-up IP / Networking: Legacy group for managing network connections like PPP/dial-up or certain VPN tools |
| 46(plugdev) | Removable Devices: Lets you mount and access external USB drives, SD cards, and cameras on desktop setups |
| 100(users) | Standard Users: A general shared group for regular non-system user accounts |
| | |

## Manage User Account
### How to add user?
```
# Use command: sudo adduser <username>
# We need administrator privileges to add a user, so we use the sudo command
username@computer-name:~$ sudo adduser newuser # newuser is username to create

# Return prompt: enter administrator password:
[sudo: authenticate] Password:

# Return prompt: enter password for new user
New password:
Retype new password:

# Return prompt after password update sucessful:
# Give Full name to a new user
passwd: password updated successfully
Changing the user information for laomeow
Enter the new value, or press ENTER for the default
        Full Name []:

# Option for Room Number
# Room Number is just free-text metadata inside the GECOS (comment) field of /etc/passwd

# Return prompt: Press enter to ignore room number
passwd: password updated successfully
Changing the user information for laomeow
Enter the new value, or press ENTER for the default
        Full Name []: Vincent Niew
        Room Number []:

# Return prompt: Work Phone and Home Phone, are optional information. Leave blank and enter to ignore
        Work Phone []:
        Home Phone []:

# Return prompt: Other, is optional free-text note for that account's GECOS comment. Leave blank and enter to ignore
        Other []:

# Return prompt for information confirmation: enter Y and enter
Is the information correct? [Y/n]

# Verify account creation: Run ls /home to confirm the new user's directory exists (accessing its contents requires sudo or switching to that user)
username@computer-name:~$ ls -la /home
```

### How to login? 
```
# Use command: su - <username>
username@computer-name:~$ sudo - username
# Enter user password

# Logout from current user
username@computer-name:~$ exit
```

### Delete the Account & Home Directory
```
username@computer-name:~$ sudo deluser --remove-home username
[sudo: authenticate] Password:
```

[Back to README.md](README.md)