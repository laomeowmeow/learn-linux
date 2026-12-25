[Back to Basic Commands](basic_commands.md)

# Playground - touch & rm command
In this file, we will learn how to create and remove a single file and multiple files using a one-line command

**Create a single file**
```
# Use command: touch <filename>.<file extension>
username@computer-name:~$ touch myFile.txt
username@computer-name:~$ ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:04 myFile.txt

# Remove a file use: rm <filename with file extension>
username@computer-name:~$ rm myFile.txt
```

**Creates or updates multiple files at once**
```
username@computer-name:~$ touch myFile_a.txt myFile_b.txt myFile_c.txt
username@computer-name:~$ ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_b.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_a.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_c.txt

# Remove files use: rm <file1> <file2> <file3>
username@computer-name:~$ rm myFile_a.txt myFile_b.txt myFile_c.txt
```

**Uses brace expansion to create numbered files**
```
username@computer-name:~$ touch myFile_{1..5}.txt
username@computer-name:~$ ls -la

# Output
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_1.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_2.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_3.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_4.txt
-rw-r--r--  1 username group    0 Dec 23 16:08 myFile_5.txt
```

**Use confirmation to delete file**
```
# It is strongly recommended to use a confirmation prompt before deleting files to prevent accidental deletion
username@computer-name:~$ rm -i myFile.txt
```

<mark>You can learn more about the touch command by reading the manual with this command: man touch</mark>

[Back to Basic Commands](basic_commands.md)