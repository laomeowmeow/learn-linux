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
| | |

### Playground with identity command

### Use command: whoami and id
```
# Who is the current user? 
# Seeing a `$` at the end of your prompt confirms you are logged in as a regular
/home/username:~$ whoami

# Output:
<your username>

# Find your id
/home/username:~$ id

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

[Back to README.md](README.md)