[Back to Basic Commands](basic_commands.md)

# Playground - mkdir command
In this file, we will learn how to create a single directory, nested directories, or multiple directories using a one-line command

**Create a single director**
```
# Use command: mkdir
/home/username:~$ mkdir myFirstDirectory
/home/username:~$ ls -la

# Output
drwxr-xr-x  2 username group 4096 Dec 23 13:19 myFirstDirectory
```

**Create nested directories**
```
# Use command: mkdir -p
# -p stands for --parents
/home/username:~$ mkdir -p myFirstDirectory/mySubDirectory1
/home/username:~$ ls -la myFirstDirectory

# Output
drwxr-xr-x  3 username group 4096 Dec 23 13:23 .
drwxr-x--- 17 username group 4096 Dec 23 13:23 ..
drwxr-xr-x  2 username group 4096 Dec 23 13:23 mySubDirectory1
```

**Create three separate directories**
```
# Use command: mkdir folder1 folder2 folder3
# Do not input comma end of the directory name
/home/username:~$ mkdir project1 project2 project3
/home/username:~$ ls -la

# Output
drwxr-xr-x  2 username group 4096 Dec 23 13:27 project1
drwxr-xr-x  2 username group 4096 Dec 23 13:27 project2
drwxr-xr-x  2 username group 4096 Dec 23 13:27 project3
```
**Use brace Expansion (Create Multiple Subdirectories in parent directory)***
```
# Use command: mkdir -p myFirstDirectory/{folder1,folder2,folder3}
/home/username:~$ mkdir -p myFirstDirectory/{project1,project2,project3}
/home/username:~$ ls -la myFirstDirectory

# Output
drwxr-xr-x  2 username group 4096 Dec 23 13:32 project1
drwxr-xr-x  2 username group 4096 Dec 23 13:32 project2
drwxr-xr-x  2 username group 4096 Dec 23 13:32 project3
```

**Use find command to search file or directory**
```
# Placing * in front of text (a prefix wildcard) matches anything ending with those characters
/home/username:~$ find */sample_1.txt

# To "find anything that matches 'sample' in the current directory
/home/username:~$ find . -name "*sample_*"
```

<mark>You can learn more about the mkdir command by reading the manual with this command: man mkdir</mark>

[Back to Basic Commands](basic_commands.md)