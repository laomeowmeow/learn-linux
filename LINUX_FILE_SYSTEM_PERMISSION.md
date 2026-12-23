# Linux File system Permission
Linux filesystem permissions are essential to learn. Once you are familiar with them, I believe you will enjoy Linux even more

## Reading Permissions
Let's run ls -la, your terminal displays a 10-character string at the start of each line, such as '-rwxr-xr-x'. What does this mean?
```
# Get Output
-rwxr-xr-x  4 username username 4096 Dec 19 16:10 projects
```
### Explanation
Character 1 (File Type). Indicates - for a regular file, d for a directory, or l for a symbolic link