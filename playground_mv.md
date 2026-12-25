[Back to Basic Commands](basic_commands.md)

# Playground - mv command
In this file, we will learn how to move or rename file or directory

**Move or rename file or directory to the same location**
```
# We will start using the -i (interactive) option with the command as a standard practice
# After rename the file combine with list command to verify
username@computer-name:~$ mv -i myFile_1.txt newFileName.txt && ls -la | find newFileName.txt

# Output:
newFileName.txt

username@computer-name:~$ mv myParentDirectory/ newDirectory/ && ls -la | find newDirectory

# Output:
newDirectory
```

**Move file or directory to other location**
```
# Use command: mv <origin_file or directory> location/<origin_file or directory>
# Move file to other location:
username@computer-name:~$ mv -i myFile_2.txt location2/ && ls -ls location2/ | find location2/*myFile*

# Output:
location2/myFile_2.txt

# Move directory to other location:
username@computer-name:~$ mv -i location2/ location1/ && ls -la | find location1

Output:
location1
.....
.....
.....
```

[Back to Basic Commands](basic_commands.md)