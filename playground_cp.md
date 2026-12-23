[Back to Basic Commands](basic_commands.md)

# Playground - cp command
In this file, we will learn how to copy file or directory without remove original source

**Copy a file to the same location**
```
# Use command: cp <origin_file> <duplicate_file>
# If you have been following the playground, you should now be comfortable using basic commands.
# Here, I will introduce the concept of combining commands, which lets you combine and execute two or more commands in a single line.

# Create a sample text file and name it as origin_file.txt to practice and use list command to verify file is created
/home/username:~$ touch origin_file.txt && ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:04 origin_file.txt

# Copy and duplicate file
/home/username:~$ cp origin_file.txt duplicated_file.txt && ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:04 origin_file.txt
-rw-r--r--  1 username group    0 Dec 23 16:05 duplicated_file.txt
```

[Back to Basic Commands](basic_commands.md)