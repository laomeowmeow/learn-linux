[Back to Basic Commands](basic_commands.md)

# Playground - cat command
Not an actual cat—the cat (concatenate) command reads files sequentially and prints their entire contents directly to your terminal screen

**Display contents in Terminal**
```
# To display contents in the file
username@computer-name:~$ cat myParentDirectory/sample_1.txt

# To display contents in the file with line number
username@computer-name:~$ cat -n myParentDirectory/sample_1.txt

# To display back to back contents from two files
username@computer-name:~$ cat myParentDirectory/sample_1.txt myParentDirectory/sample_2.txt 
```

**Use the grep command to search for a keyword in a file**
```
username@computer-name:~$ cat myParentDirectory/sample_1.txt | grep "amet"

```

[Back to Basic Commands](basic_commands.md)