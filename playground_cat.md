[Back to Basic Commands](basic_commands.md)

# Playground - cat command
Not an actual cat—the cat (concatenate) command reads files sequentially and prints their entire contents directly to your terminal screen

**Display contents in Terminal**
```
# To display contents in the file
/home/username:~$ cat myParentDirectory/sample_1.txt

# To display contents in the file with line number
/home/username:~$ cat -n myParentDirectory/sample_1.txt

# To display back to back contents from two files
/home/username:~$ cat myParentDirectory/sample_1.txt myParentDirectory/sample_2.txt 
```

**Use the grep command to search for a keyword in a file**
```
/home/username:~$ cat myParentDirectory/sample_1.txt | grep "amet"

```

[Back to Basic Commands](basic_commands.md)