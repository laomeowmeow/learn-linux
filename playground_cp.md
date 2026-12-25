[Back to Basic Commands](basic_commands.md)

# Playground - cp command
In this file, we will learn how to copy file or directory without remove original source

**Copy a file to the same location**
```
# Use command: cp <origin_file> <duplicate_file>
# If you have been following the playground, you should now be comfortable using basic commands.
# Here, I will introduce the concept of combining commands, which lets you combine and execute two or more commands in a single line.

# 1. Create a sample text file and name it as origin_file.txt to practice and use list command to verify file is created
username@computer-name:~$ touch origin_file.txt && ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:04 origin_file.txt

# 2. Copy and duplicate file
username@computer-name:~$ cp origin_file.txt duplicated_file.txt && ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:04 origin_file.txt
-rw-r--r--  1 username group    0 Dec 23 16:05 duplicated_file.txt
```

**Copy a file from current file locatiion to other location**
```
# Use command: cp <origin_file> location2/<filename>
# Note that this command does not copy to location that not exist
username@computer-name:~$ cp origin_file.txt location2/origin_file.txt && ls -la location2

# Output
-rw-r--r--  1 username group    0 Dec 23 16:05 .
-rw-r--r--  1 username group    0 Dec 23 16:06 ..
-rw-r--r--  1 username group    0 Dec 23 16:06 origin_file.txt
```
**Copy all files to other location**
```
# 1. Create two directories
# 2. Create two file in myParentDirectory
username@computer-name:~$ mkdir myParentDirectory mySecondDirectory
username@computer-name:~$ touch myParentDirectory/sample_{1..2}.txt
username@computer-name:~$ ls -la && ls -la myParentDirectory

# Output
drwxrwxr-x  2 username group 4096 Dec 24 09:30 myParentDirectory
drwxrwxr-x  2 username group 4096 Dec 24 09:30 mySecondDirectory

drwxrwxr-x  2 username group 4096 Dec 24 09:31 .
drwxr-x--- 30 username group 4096 Dec 24 09:30 ..
-rw-rw-r--  1 username group    0 Dec 24 09:31 sample_1.txt
-rw-rw-r--  1 username group    0 Dec 24 09:31 sample_2.txt

# 3. Practice copy all files to mySecondDirectory
username@computer-name:~$ cp myParentDirectory/* mySecondDirectory/

# Output - mySecondDirectory
drwxrwxr-x  2 username group 4096 Dec 24 09:35 .
drwxr-x--- 30 username group 4096 Dec 24 09:30 ..
-rw-rw-r--  1 username group    0 Dec 24 09:35 sample_1.txt
-rw-rw-r--  1 username group    0 Dec 24 09:35 sample_2.txt

```

# Try to use -i interactive, prompts before overwriting an existing destination file 
```
username@computer-name:~$ cp -i origin_file.txt duplicated_file.txt
# If file already existed, will prompt to ask overwrite
cp: overwrite 'duplicated_file.txt'?
```
<mark>You can learn more about the cp command by reading the manual with this command: man cp</mark>

[Back to Basic Commands](basic_commands.md)