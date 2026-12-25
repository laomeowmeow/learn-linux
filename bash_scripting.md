[Back to README.md](README.md)

# Bash shell Scripting & Functions
A Bash script is a plain-text file containing a sequence of Linux commands that run automatically, and a function is a reusable block of code inside that script that performs a specific task. In a working environment, being able to write Bash scripts helps you reuse functions and automate processes to manage your servers and systems

## Learn Variable
A variable is a named storage location in memory that holds a value—such as a path, number, string, or flag—that can be read, updated, or passed to commands and scripts

Think of a variable as a container that stores your data. When you need to use it, instead of repeatedly rewriting a long string of characters, you just call it to reuse it

### Playground with varriable
Define a variable and store in the memory and call the stored data to print on Terminal
```
/home/username:~$ my_first_variable="Hello World"

# Use echo command to print stored varaible
/home/username:~$ echo $my_first_variable

Expected output:
Hello World
```

Now let's play with the stored variable and concatenate it with description
```
username@computer-name:~$ echo $my_first_varaible is my first stored variable
# Output:
Hello World is my first stored variable

username@computer-name:~$ echo Why Programmer like to use $my_first_variable
# Output:
echo Why Programmer like to use $my_first_varaible

username@computer-name:~$ echo I want to print my varaible - $my_first_variable
# Output:
I want to print my variable - Hello World
```

Basic Concatenation (Variables + Text)
```
username@computer-name:~$ first_name="John"
username@computer-name:~$ echo first_name
# Output:
John

username@computer-name:~$ last_name="Doe"
username@computer-name:~$ echo last_name
# Output:
Doe

username@computer-name:~$ full_name="$first_name $last_name"
username@computer-name:~$ echo full_name
# Output:
John Doe

# Combine variable with text (e.g., building a file path)
username@computer-name:~$ dir="/var/log"
username@computer-name:~$ file="app.log"
username@computer-name:~$ full_path="$dir/$file"
username@computer-name:~$ echo "$full_path"
# Output:
/var/log/app.log
```

Appending with +=
```
username@computer-name:~$ message="Hello"
username@computer-name:~$ message+=" World"
username@computer-name:~$ echo "$message"
# Output:
Hello World
```

Use Curly Braces, wrap the variable in {}
```
env="prod"

# Wrong: Linux looks for a variable named $env_backup
echo "$env_backup"       # Output: (blank)

# Right: Curly braces isolate the variable name
echo "${env}_backup"     # Output: prod_backup
```

### Use declare and unset
**declare** is a Bash built-in that only shows and manages variables inside your current shell session

**unset** completely deletes a variable (or function) from your current shell's memory

```
# Shows your current shell's memory
username@computer-name:~$ declare -p
```

```
# Remove variable
username@computer-name:~$ unset <variable name>
```

[Back to README.md](README.md)