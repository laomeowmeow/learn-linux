# Linux File system Permission
Linux file system permissions are essential to learn. Once you are familiar with them, I believe you will enjoy Linux even more

## Reading Permissions
Let's run ls -la, your terminal displays a 10-character string at the start of each line, such as '-rwxr-xr-x ....'. What does this mean?
```
# Get Output
- rwx r-x r-x 4 username groupname 4096 Dec 19 16:10 projects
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
1. Character 1 (File Type)- Display '-': a regular file, 'd': a directory, or 'l': a symbolic link
2. Characters 2–4 (User / u)- Owner (User) Permissions for the individual user who owns the file
3. Characters 5-7 (Group / g)- Permissions granted to users who are members of the file or directory's owning group
4. Hard link count- Number of directory entries pointing to this inode. For a directory, this is typically 2 (. and ..) plus one per immediate subdirectory
5. Owner (user)- Account/ name that owns this entry
6. Group- The primary group associated with this entry
7. File size in bytes
8. Date & Time stamp
9. Directory or Filename

## Permission Types & Octal Values
Each triad uses three permission flags, which also map to numeric (octal) values:
| Symbol | Name | Value | Meaning |
| --- | --- | --- | --- |
| r | Read | 4 | List (ls), View or copy file contents |
| w | Write | 2 | Create, rename, or delete files contents |
| x | Execute | 1 | Run the file as a program or script |
| - | None | 0 | Permission is denied |
