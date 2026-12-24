[Back to README.md](README.md)

# Linux File system Permission
Linux file system permissions are essential to learn. Once you are familiar with them, I believe you will enjoy Linux even more

## Reading Permissions
When you run ls -la, your terminal displays a 10-character string at the start of each line, such as '-rwxrwxrwx ....'. What does this mean?
```
# Get Output
- rwx rwx rwx 4 username groupname 4096 Dec 19 16:10 projects
- --- --- --- - -------- --------  ---- ------------ --------
|   |   |   | |   |         |       |     |           |_ _ _ _ Name
|   |   |   | |   |         |       |     |_ _ _ _ _ _ _ _ _ _ Date & Time stamp
|   |   |   | |   |         |       |_ _ _ _ _ _ _ _ _ _ _ _ _ File size in bytes
|   |   |   | |   |         |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Group
|   |   |   | |   |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Owner (user)
|   |   |   | |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Hard link count
|   |   |   |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Characters 8-10
|   |   |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Characters 5-7
|   |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Characters 2-4
|_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ Character 1

```
### Metadata Explanation
1. Character 1 (File Type)- Display '-' for a regular file, 'd' for a directory, or 'l' for a symbolic link
2. Characters 2–4 (User / u)- Owner (User) Permissions for the individual user who owns the file
3. Characters 5-7 (Group / g)- Permissions granted to users who are members of the file or directory's owning group
4. Characters 8-10 (Others / o)- Permissions granted to everyone else
5. Hard link count- Number of directory entries pointing to this inode. For a directory, this is typically 2 (. and ..) plus one per immediate subdirectory
6. Owner (user)- Account/ name that owns this entry
7. Group- The primary group associated with this entry
8. File size in bytes
9. Date & Time stamp
10. Directory or Filename

## Permission Types & Octal Values
Each triad uses three permission flags, which also map to numeric (octal) values:
| Symbol | Name | Value | Meaning |
| --- | --- | --- | --- |
| r | Read | 4 | List (ls), View or copy file contents |
| w | Write | 2 | Create, rename, or delete files contents |
| x | Execute | 1 | Run the file as a program or script |
| - | None | 0 | Permission is denied |

To calculate a numeric permission set, sum the values for each triad (ignoring the first file-type character).

For example, **`-rwxrwxrwx`** results in **`777`**:
* **Characters 2–4 (User):** `r` (4) + `w` (2) + `x` (1) = **`7`**
* **Characters 5–7 (Group):** `r` (4) + `w` (2) + `x` (1) = **`7`**
* **Characters 8–10 (Others):** `r` (4) + `w` (2) + `x` (1) = **`7`**

Another common example in Linux is securing an SSH private key file:
```bash
chmod 600 ~/.ssh/id_ed25519
```
This command instructs the system to allow **only the file's owner** to read and write to the file, while denying access to group or everyone else:

* **`6` (Owner):** Read (4) + Write (2) = Can view and edit the file.
* **`0` (Group):** No permissions = Access denied.
* **`0` (Others):** No permissions = Access denied.

[Back to README.md](README.md)