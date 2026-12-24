# Basic commands cheatsheet
This repository contains a cheat sheet of essential Linux commands and their use cases. I hope it helps everyone learn faster and appreciate the benefits of the CLI.

### Cheatsheet Table
| Command | Use case and purpose |
| --- | --- |
| pwd | Prints your current working directory (the CLI equivalent of looking at the address bar in a GUI) |
| whoami | Prints the effective username of the currently active user in current terminal session |
| ls | Lists files and directories in your current location (prefer to use ls -la to show hidden files and permissions) |
| cd | Change your current directory: use cd .. to go up one level, cd ~ go to home directory |
| mkdir | Create a new directory - [Make directory Playground](playground_mkdir.md) |
| rmdir and rm <name> | Remove file/ directory or deletes an empty directory - [Remove directory Playground](playground_rmdir.md) |
| touch and rm | Create a new file - [Create & Remove file Playground](playground_touch.md) |
| cp | Copy command duplicates files and directories from a source location to a destination without removing the original - [Copy file or directory Playground](playground_cp.md) |
| mv | Moves or renames a file or directory - [Move or rename file or directory Playground](playground_mv.md) |
| cat | View contents in terminal - [Cat Playground](playground_cat.md) |
| sudo | Run command with administrator privilage |
 apt | Debian package manager used to install, update, and remove software (e.g., sudo apt install). We will use apt because our demos and learning materials run on Ubuntu, which is based on Debian. |
| | |

### A playground with sample Linux commands and outputs
```
# Use command: pwd
/home/username:~$ pwd
# Output
/home/username
```
```
# Use command: whoami
/home/username:~$ whoami
# Output
username
```
```
# Use command: ls
/home/username:~$ ls
# Output directories or files that in the /home/username
projects  tutorials

# Use command: ls -la
/home/username:~$ ls -la
drwxr-xr-x  4 username username 4096 Dec 19 16:10 projects
drwxr-xr-x  3 username username 4096 Dec 21 22:16 tutorials

# Use ls or ls -la followed by a directory name: ls -la <directory name>
# This speeds up navigating to a directory and listing its contents
/home/username:~$ ls -la projects

# Output
drwxr-xr-x  8 username username 4096 Dec 18 19:56 nextjs_project
```

```
# Use command: ls -la | less
# View output one page at a time with less and scroll to the end
/home/username:~$ ls -la | less
```
<mark>Please review LINUX_FILE_SYSTEM_PERMISSION.md to better understand Linux filesystem permissions</mark>

```
# Use command: cd
/home/username:~$ cd projects
# Output
/home/username:~/projects$

# Use command: cd ..
/home/username:~/projects$ cd ..
# Output
/home/username:~$

# Use command: cd ~
/home/username:~/projects$ cd ~ # instead of use cd /home/username
# Output
/home/username:~$
```

[Back to README.md](README.md)