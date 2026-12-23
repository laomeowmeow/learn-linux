[Back to Basic Commands](basic_commands.md)

# Playground - touch & rm command
In this file, we will learn how to create and remove a single file and multiple files using a one-line command

**Create a single file**
```
# Use command: touch <filename>.<file extension>
/home/username:~$ touch myFile.txt
/home/username:~$ ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:04 myFile.txt

# Remove a file use: rm <filename with file extension>
/home/username:~$ rm myFile.txt
```

**Creates or updates multiple files at once**
```
/home/username:~$ touch myFile_a.txt myFile_b.txt myFile_c.txt
/home/username:~$ ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_b.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_a.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_c.txt

# Remove files use: rm <file1> <file2> <file3>
/home/username:~$ rm myFile_a.txt myFile_b.txt myFile_c.txt
```


[Back to Basic Commands](basic_commands.md)