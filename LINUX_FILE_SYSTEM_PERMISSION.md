# Linux File system Permission
Linux filesystem permissions are essential to learn. Once you are familiar with them, I believe you will enjoy Linux even more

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
### Explanation
Character 1 (File Type)- Display '-': a regular file, 'd': a directory, or 'l': a symbolic link
Characters 2–4 (User / u)- Owner (User) Permissions for the individual user who owns the file
Characters 5-7 (Group / g)- Permissions granted to users who are members of the file or directory's owning group
Hard link count- Number of directory entries pointing to this inode. For a directory, this is typically 2 (. and ..) plus one per immediate subdirectory
Owner (user)= name of the owner