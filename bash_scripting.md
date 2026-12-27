[Back to README.md](README.md)

# Bash shell Scripting & Functions
A Bash script is a plain-text file containing a sequence of Linux commands that run automatically, and a function is a reusable block of code inside that script that performs a specific task. In a working environment, being able to write Bash scripts helps you reuse functions and automate processes to manage your servers and systems

Tip: Mastering scripting and functions here gives you a strong foundation that makes learning any programming language much faster.

## Topic
* [Learn Variable](#Learn-Variable)
* [Use declare and unset](#use-declare-and-unset)
* [Learn Arguments and User Input](#Learn-Arguments-and-User-Input)
* [Conditionals](#Conditionals)
* [Loops](#loops)
* [Arrays & Strings](#Arrays-and-Strings)
* [Redirection, Pipes, and Command Substitution](#Redirection-Pipes-and-Command-Substitution)
* [Functions and Variable Scope](#Functions-and-Variable-Scope)

## Learn Variable
A variable is a named storage location in memory that holds a value—such as a path, number, string, or flag—that can be read, updated, or passed to commands and scripts

Think of a variable as a container that stores
 your data. When you need to use it, instead of repeatedly rewriting a long string of characters, you just call it to reuse it

### Playground with variable
Define a variable and store in the memory and call the stored data to print on Terminal
```
/home/username:~$ my_first_variable="Hello World"

# Use echo command to print stored variable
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

## Use declare and unset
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

## Learn Arguments and User Input
### Arguments
Command-line arguments are values you pass right after the script name when running it from the terminal. Inside the script, Bash automatically assigns these values to numbered variables called positional parameters

### Playground with Argument
Hope this playground helps you grasp the argument concept

```
# Use nano (GNU nano - nano, is a lightweight command-line text editor) to create and script file named it "print_user.sh"
username@computer-name:~$ nano print_user

# Copy this script into the file, then Press Ctrl + x and Y to save the file

#!/bin/bash
# $1 is a first name argument
# $2 is a last name argument

firstname="$1"
lastname="$2"

# print arguments
echo My name is "$1" "$2"

# Make the script file executable
username@computer-name:~$ chmod +x print_user.sh

# Execute the print_user.sh with arguments
# First set command: ./print_user - is execute script
# Input first argument - "John"
# Imput second argument - "Doe"

username@computer-name:~$ ./print_user "John" "Doe"

# Output
My name is John Doe
```

### User Input
When you want a script to pause and ask the user a question during execution, use the built-in read command. It waits for the user to type text and press Enter, then saves the response into a variable

### Playground with User Input
```
username@computer-name:~$ read -p "Enter your username: " username
username@computer-name:~$ read -s -p "Enter a password: " password
username@computer-name:~$ echo "" # Prints a newline after hidden input

username@computer-name:~$ echo "Account ready for user: $username"
username@computer-name:~$ echo $username
username@computer-name:~$ echo $password
```

## Conditionals
Conditionals are one of the most useful things to learn in Bash scripting. Normally, a script just runs commands blindly from top to bottom. Conditionals give your script a "brain" to check a situation first—for example, seeing if a folder already exists—and then pick the right action based on the answer

### Comparison Operators Cheat Sheet

| Meaning | Symbol Operator | Character Operator |
| --- | --- | --- |
| Equal | == | -eq |
| Not equal | != | -ne |
| Greater than | > | -gt |
| Greater or equal | >= | -ge |
| Less Than | < | -lt |
| Less or equal | <= | -le |
| AND, Match both conditions are true | `&&` | -a older syntax |
| OR (Either check can pass) | `\|\|` | `-o` (older syntax) |
| | |

### Bash conditional rules (cheat sheet):
- Math / numbers (arithmetic operators: ==, !=, >=, <=, >, <) → (( ... ))
- Strings, files, patterns & test flags (==, !=, -f, -d, -z, =~) → [[ ... ]]
- (Note: [[ ... ]] also supports numeric flags like -eq and -ge, though (( ... )) is usually cleaner for math.)

### Use if statement - Example with Math or Numbers Only
```
username@computer-name:~$ my_age=20
username@computer-name:~$ echo $my_age
20
username@computer-name:~$ if (( "$my_age" > 18 )); then echo "Access granted"; fi

# Output:
Access granted
```

### Use if statement - Example with String
```
username@computer-name:~$ my_name="John"
username@computer-name:~$ echo $my_name
20
username@computer-name:~$ if [[ "$my_name" != "" ]]; then echo "He is $my_name"; fi

# Output:
He is John
```

### Use if ... else statement example

```
username@computer-name:~$ count=0 && echo $count
# Output:
0
username@computer-name:~$ if [ "$count" -ne 5 ]; then echo "Not Five"; else echo "Hooray! you got it right!"; fi
# Output:
Not Five
# Now change count to 5 and execute the if else statement
username@computer-name:~$ count=5
username@computer-name:~$ if [ "$count" -ne 5 ]; then echo "Not Five"; else echo "Hooray! you got it right!"; fi
# Output:
Hooray! you got it right!
```

### Use if ... elif ... else statement example

```
username@computer-name:~$ if [ "$count" -eq 5 ]; then echo "Hooray! You got it right!"; elif [ "$count" -lt 5 ]; then echo "Too low"; else echo "Too high"; fi
Too low
```

### Use case
Use case when checking one value against multiple fixed patterns

<mark>If you have been following my learning path, you have always seen username@computer-name:~$. I originally included it to simulate a real terminal session. From this point forward in the documentation, I will remove the prompt and show only the commands.</mark>

```
# Create variable
choice="start"

# Use case example
case "$choice" in
  start) echo "Starting..." ;;
  stop)  echo "Stopping..." ;;
  *)     echo "Unknown option" ;;
esac
```

## Loops
A loop in Linux Bash scripting is a control structure that repeats a block of commands automatically until a specific condition is met or every item in a list has been processed

* for loops: iterating over lists, globs (*.log), or ranges
* while loops: reading files line-by-line (while IFS= read -r line) or polling until a condition changes
* until loops: running until a command succeeds
* Loop controls: break and continue

### Basic Loop 
```
for fruit in Apple Banana Cherry; do
  echo "I like $fruit"
done

# Output:
I like Apple
I like Banana
I like Cherry
```

### Looping Over Variables and Command Output
```
# Create variable
names="Hassan Muttu Alex"

# Looping with variable list
for name in $names; do
  echo "$name"
done
```

```
# Looping with Command substitution
for user in $(cut -d: -f1 /etc/passwd | head -n 5); do
  echo "$user"
done
```
Explanation for the Command substitution

Step-by-Step Breakdown
1. cut -d: -f1 /etc/passwd
	• /etc/passwd stores system user account details separated by colons (:), such as root:x:0:0:root:/root:/bin/bash.
	• -d: sets the delimiter (separator) to a colon (:).
	• -f1 grabs only the 1st field (the username) from every line.
2. | head -n 5
	• The pipe (|) sends that list of usernames to head -n 5, which keeps only the first 5 lines (typically system accounts like root, daemon, bin, sys, sync).
3. $( ... ) (Command Substitution)
	• Runs the pipeline inside the parentheses first and feeds its output list into the for loop.
4. for user in ...; do echo "$user"; done
	• Loops through those 5 usernames one by one, temporarily storing each name in the user variable and printing it with echo "$user".

### Globbing (Files & Directories)
Globbing is pathname expansion (or wildcard matching)
```
# Navigate to the directory
cd /var/log

for file in *.log; do
  [ -e "$file" ] || continue   # handles "no matching files" safely
  echo "Processing $file"
done
```

### Brace Ranges (Number & Letter Sequences)
```
for i in {1..5}; do
  echo "Sequence $i"
done
```

### Classic Loop
Familiar if you’ve seen C, Java, or JavaScript
```
for ((i = 0; i < 5; i++)); do
  echo "Index: $i"
done
```

### Looping Over Script Arguments
Earlier, we created a script file and passed arguments to it when running it. Now, let's combine that technique with loops to process multiple arguments at once

```
# Create a script file with nano 
nano loop_arg.sh

# Copy this script to shell file
for arg; do
  echo "Arg: $arg"
done

# Make the file executable
chmod +x loop_arg.sh

# Execute the file with argument
./loop_arg.sh my_argument

# Output:
Arg: my_argument
```

### Loop Control and Saving Output
```
# Execute this loop script and use cat to print the output.txt file
for i in {1..3}; do
  echo "Line $i"
done > output.txt

# Use cat command
cat output.txt
```

## Arrays
Once you get comfortable with arrays and strings, your Bash scripts start working like real programs. In a real working environment, you will rely on them to hold lists of files, extract parts of file paths, and set safe default values so your scripts don't break

### Indexed Arrays
In Bash, arrays are zero-indexed, meaning counting always starts at 0, and you read a specific item using ${array_name[index]}

```
# Create array variables
fruits=("Apple" "Banana" "Cherry") 

# Get an item by its array index
echo "${fruits[0]}"   # Output: Apple
echo "${fruits[1]}"   # Output: Banana
echo "${fruits[2]}"   # Output: Cherry
```

### Custom / Sparse Array 
```
# Create array with custom index
fruits=([0]="Apple" [1]="Banana" [3]="Cherry")

# Get an item by its array index
echo "${fruits[0]}"  # Output: Apple
echo "${fruits[1]}"  # Output: Banana
echo "${fruits[2]}"  # Output: (empty, because index 2 was skipped)
echo "${fruits[3]}"  # Output: Cherry

```

### Adding, updating, and looping
```
fruits+=("Mango")        # Append
fruits[1]="Blueberry"    # Replace index 1

for fruit in "${fruits[@]}"; do
  echo "I like $fruit"
done
```

### Associative Arrays (Key-Value Maps)
Associative arrays let you look up values by name instead of index

```
declare -A names=(
  [person1]=Hassan
  [person2]=Muttu
  [person3]=Alex
)
keys=(person1 person2 person3)

echo "${names[person1]}"
echo "${names[person2]}"
echo "${names[person3]}"

for name in "${keys[@]}"; do
  echo "$name -> ${names[$name]}"
done
```

## Redirection, Pipes, and Command Substitution
Redirection, pipes, and command substitution are how Bash connects commands together

### File Descriptors & Redirection
- 0 (stdin): Standard input (keyboard by default)
- 1 (stdout): Standard output (normal results)
- 2 (stderr): Standard error (error/warning messages)

### Common operators

| Syntax | Purpose | Playground | Explanation |
| --- | --- | --- | --- |
| > | Overwrite stdout (Standard output) to file | ip a > my_ip_address.txt | This uses the ip a command to print your network details and writes them into the file. It is described as "overwriting" because the > operator replaces any existing content inside the file |
| >> | Append stdout to a file | `date >> file.txt && ls -la \| less >> file.txt` | This command appends the current date and time to file.txt, and if that succeeds, runs ls -la through less and appends the file list to the same file |
| < | Feeds the file through stdin | sort < file.txt | It takes the contents of file.txt, feeds them into sort, and prints the sorted list on screen without changing the file |
| 2> | Redirect stderr to a file | find /ect -name "*.conf" 2> errors.txt | Redirect stderr to a file | `find /ect -name "*.conf" 2> errors.txt` | his command demonstrates what happens when find cannot locate the /ect directory and saves the error message to errors.txt |
| 2>/dev/null | to discard error message | rm missing.txt 2>/dev/null > errors.txt | Tries to delete missing.txt and redirects any error messages (stderr, fd 2) into errors.txt instead of printing them to the terminal |
| &> | Redirect both stdout and stderr | ./backup.sh &> all.log | ./backup.sh &> all.log runs the backup.sh script and saves both normal output (stdout) and error messages (stderr) into all.log (overwriting all.log if it already exists) |
| 2>&1 | Send stderr wherever stdout goes | ./backup.sh > out.log 2>&1 | Runs backup.sh and saves both standard output and errors to out.log |
| | | |

### Use Here Document (<<EOF) combined with output redirection (>)
```
# Multi-line text fed into a command
cat <<EOF > hello_file.txt
Hello World
Hello Kitty
EOF

# cat hello_file.txt
```

### Use a Here String (`<<<`) to feed a string directly into `read` and split it into variables
```
line="alice:1001:1001:/home/alice:/bin/bash"
IFS=':' read -r username uid gid home shell <<< "$line"
echo "$username uses $shell"
```

### Use Pipes (|)
A pipe connects the stdout of one command directly to the stdin of the next
```
cut -d: -f7 /etc/passwd | sort | uniq
```

### Command Substitution ($(...))
Command substitution lets you run a command and save its output inside a variable, or drop it straight into another command
```
now=$(date "+%Y-%m-%d %H:%M:%S")
user_count=$(wc -l < /etc/passwd)
echo "Report generated at $now ($user_count entries)"
```

### Functions and Variable Scope
Practical sample of a Bash function using local variables
```
# Understand the syntax used to define a function in Bash
function_name(){
    ...
}
```

```
# Practical sample of a Bash function using local variables
function_name() {
  local str1="$1"
  local str2="$2"

  echo "First argument: $str1"
  echo "Second argument: $str2"
}

# Calling the function (no parentheses here either):
function_name "hello" "world"
```

[Back to README.md](README.md)