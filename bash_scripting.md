[Back to README.md](README.md)

# Bash Shell Scripting & Functions

A Bash script is a plain-text file containing a sequence of Linux commands that run automatically, and a function is a reusable block of code inside that script that performs a specific task. In production, Bash scripts help you automate backups, inspect logs, and manage servers reliably.

> **Tip:** Mastering scripting and functions builds mental models—state, branching, iteration, I/O, and scoping—that transfer to almost any programming language.

## Topics

1. [Variables, Quoting & Environment](#variables-quoting--environment)
2. [Arguments & User Input](#arguments--user-input)
3. [Redirection, Pipes & Command Substitution](#redirection-pipes--command-substitution)
4. [Strings & Parameter Expansion](#strings--parameter-expansion)
5. [Conditionals & Exit Codes](#conditionals--exit-codes)
6. [Loops](#loops)
7. [Arrays](#arrays)
8. [Functions, `declare`, `unset` & Variable Scope](#functions-declare-unset--variable-scope)
9. [Safer Scripts & Debugging](#safer-scripts--debugging)

---

## Variables, Quoting & Environment

A variable is a named storage location in memory that holds a value (such as a path, number, string, or flag).

```bash
my_first_variable="Hello World"
echo "$my_first_variable"
# Output: Hello World
```

### Concatenation and Appending

```bash
first_name="John"
last_name="Doe"
full_name="$first_name $last_name"
echo "$full_name"
# Output: John Doe

dir="/var/log"
file="app.log"
echo "$dir/$file"
# Output: /var/log/app.log

message="Hello"
message+=" World"
echo "$message"
# Output: Hello World
```

### Single Quotes vs. Double Quotes

- **Double quotes (`"..."`)**: Expand `$variables` and `$(commands)`.
- **Single quotes (`'...'`)**: Treat everything literally.

```bash
name="Alex"
echo "Hi, $name"   # Output: Hi, Alex
echo 'Hi, $name'   # Output: Hi, $name
```

### Exporting to Child Processes
The `export` command marks a variable so that it is inherited by any child processes or scripts started from the current shell.

*   **Regular variables** (`VAR="value"`) exist only in the current shell.
*   **Exported variables** (`export VAR="value"`) are passed down to subshells and external programs.

Syntax formats
```bash
export API_KEY="1234"

export APP_ENV="staging"
```

---

## Arguments & User Input

### Positional Parameters

When you run a script, arguments are available as `$1`, `$2`, etc.

- `$0`: Script name/path as invoked
- `$#`: Number of arguments passed
- `"$@"`: All arguments preserved individually (safest way to forward args)

Create `print_user.sh`:

```bash
#!/usr/bin/env bash

if [ "$#" -lt 2 ]; then
  echo "Usage: $0 <first_name> <last_name>" >&2
  exit 1
fi

firstname="$1"
lastname="$2"
echo "My name is $firstname $lastname"
```

Run it:

```bash
chmod +x print_user.sh
./print_user.sh "John" "Doe"
# Output: My name is John Doe
```

### Interactive Input (`read`)

```bash
read -r -p "Enter your username: " username
read -r -s -p "Enter a password: " password
echo ""
echo "Account ready for user: $username"
```

---

## Redirection, Pipes & Command Substitution

File descriptors:
- `0` (`stdin`): Standard input
- `1` (`stdout`): Standard output
- `2` (`stderr`): Standard error

| Operator | Purpose | Example |
| --- | --- | --- |
| `>` | Overwrite `stdout` to file | `ip a > my_ip_address.txt` |
| `>>` | Append `stdout` to file | `date >> file.txt && ls -la >> file.txt` |
| `<` | Feed file into `stdin` | `sort < file.txt` |
| `2>` | Redirect `stderr` to file | `find /etc -name "*.conf" 2> errors.txt` |
| `2>/dev/null` | Discard `stderr` | `rm missing.txt 2>/dev/null` |
| `&>` | Redirect both `stdout` and `stderr` | `./backup.sh &> all.log` |
| `2>&1` | Send `stderr` to wherever `stdout` goes | `./backup.sh > out.log 2>&1` |

### Here Documents & Here Strings

```bash
cat <<'EOF' > hello_file.txt
Hello World
Hello Kitty
EOF

line="alice:1001:1001:/home/alice:/bin/bash"
IFS=':' read -r username uid gid home shell <<< "$line"
echo "$username uses $shell"
```

### Pipes & Command Substitution

```bash
cut -d: -f7 /etc/passwd | sort | uniq

now=$(date "+%Y-%m-%d %H:%M:%S")
user_count=$(wc -l < /etc/passwd)
echo "Report generated at $now ($user_count entries)"
```

---

## Strings & Parameter Expansion

```bash
path="/var/log/nginx/access.log"
file="${path##*/}"        # access.log (basename)
dir="${path%/*}"          # /var/log/nginx (dirname)
name="${file%.log}"       # access (strip extension)
replaced="${file/log/txt}" # access.txt

echo "Length: ${#file}"
echo "Default env: ${TARGET_ENV:-production}"
```

---

## Conditionals & Exit Codes

Every command returns an exit code (`0` = success, non-zero = failure). Inspect the last one with `$?`.

### Cheat Sheet

| Check Type | Preferred Construct | Common Operators |
| --- | --- | --- |
| Arithmetic / integers | `(( ... ))` | `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `\|\|` |
| Strings, globs, regex | `[[ ... ]]` | `==`, `!=`, `-z`, `-n`, `=~` |
| Files & directories | `[[ ... ]]` | `-e`, `-f`, `-d`, `-r`, `-w`, `-x` |

### Examples

```bash
count=5
if (( count == 5 )); then
  echo "Hooray! You got it right!"
elif (( count < 5 )); then
  echo "Too low"
else
  echo "Too high"
fi

file="/etc/hosts"
if [[ -f "$file" ]]; then
  echo "$file exists"
fi

choice="start"
case "$choice" in
  start) echo "Starting..." ;;
  stop)  echo "Stopping..." ;;
  *)     echo "Unknown option" ;;
esac
```

---

## Loops

### `for` Loops (Lists, Globs, Ranges, C-Style, Args)

```bash
for fruit in Apple Banana Cherry; do
  echo "I like $fruit"
done

for file in /var/log/*.log; do
  [[ -e "$file" ]] || continue
  echo "Processing $file"
done

for i in {1..3}; do
  echo "Line $i"
done > output.txt

for ((i = 0; i < 3; i++)); do
  echo "Index: $i"
done

for arg in "$@"; do
  echo "Arg: $arg"
done
```

### `while` and `until` Loops + `break` / `continue`

```bash
while IFS= read -r line; do
  [[ -z "$line" ]] && continue
  echo "LINE: $line"
done < /etc/hosts

attempt=0
until (( attempt >= 3 )); do
  attempt=$((attempt + 1))
  echo "Attempt $attempt"
  if (( attempt == 2 )); then
    break
  fi
done
```

---

## Arrays

### Indexed & Sparse Arrays

```bash
fruits=("Apple" "Banana" "Cherry")
fruits+=("Mango")
fruits[1]="Blueberry"

for fruit in "${fruits[@]}"; do
  echo "I like $fruit"
done

sparse=([0]="Apple" [3]="Cherry")
echo "${sparse[0]} / ${sparse[2]:-empty} / ${sparse[3]}"
```

### Associative Arrays (Key-Value Maps)

```bash
declare -A roles=(
  [alice]="admin"
  [bob]="viewer"
)

for user in "${!roles[@]}"; do
  echo "$user -> ${roles[$user]}"
done
```

---

## Functions, `declare`, `unset` & Variable Scope

By default, variables assigned inside a function are **global** (unless declared `local`).

```bash
GLOBAL_VAR="initial"

update_demo() {
  local local_msg="scoped to function"
  GLOBAL_VAR="modified"
  echo "$local_msg | $1"
}

update_demo "arg1"
echo "GLOBAL_VAR is now: $GLOBAL_VAR"

declare -p GLOBAL_VAR
unset GLOBAL_VAR
```

Functions return a numeric status code via `return` (0–255); to return text or computed values, `echo` inside the function and capture it with `$(...)`.

---

## Safer Scripts & Debugging

```bash
#!/usr/bin/env bash
set -euo pipefail
```

- `-e`: Exit immediately if a command fails.
- `-u`: Treat unset variables as errors.
- `-o pipefail`: Fail a pipeline if any command in it fails.
- Trace execution without editing the file: `bash -x ./script.sh`

[Back to README.md](README.md)