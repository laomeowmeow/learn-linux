[Back to Basic Commands](basic_commands.md)

# Playground - rmdir command
In this file, we will learn how to remove empty single directory, nested directories, or multiple directories using a one-line command

**Remove an empty directory**
```
# Use command: rmdir
/home/username:~$ rmdir parentDirectory

# If inside the directory not empty: Output
rmdir: failed to remove 'parentDirectory': Directory not empty
```

**Remove nested directories**
```
# Use command: rmdir parentDirectory/subdirectory
/home/username:~$ rmdir parentDirectory/subdirectory
```

**Remove multiple directories**
```
# Use command: rmdir <directory1> <directory2> <directory3>
/home/username:~$ rmdir project1 project2 project3
```

**Brace Expansion (Multiple Subdirectories)**
```
# Removes empty subfolders inside 'parentDirectory/'
/home/username:~$ rmdir parentDirectory/{subdirectory1,subdirectory2,subdirectory3}

# Removes non-empty subfolders inside 'parentDirectory/'
/home/username:~$ rm -r parentDirectory/{subdirectory1,subdirectory2,subdirectory3}
```

**Remove directory with confirmation is strong recommended**
```
bash
# Prompts you before deleting an empty directory
/home/username:~$ rm -d -i parentDirectory

# Prompts you before deleting each item inside a non-empty directory
/home/username:~$ rm -ri parentDirectory
```

<mark>You can learn more about the rmdir command by reading the manual with this command: man rmdir</mark>

[Back to Basic Commands](basic_commands.md)