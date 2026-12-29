# Bash Shell Scripting

## 1. Introduction

Bash (Bourne Again Shell) is a command-line shell and scripting language commonly used on Linux systems. It lets me run commands interactively and combine commands into scripts to automate repeatable tasks.

A Bash script is a text file containing shell commands and programming constructs such as variables, conditions, loops, and functions.

### Why Bash is useful in DevOps

Bash is useful when an automation task mainly involves Linux commands, files, directories, processes, services, logs, or command-line tools.

Common examples include checking disk and memory usage, verifying application processes, managing files, collecting logs, running build or deployment commands, and automating repeatable server administration tasks.

Bash often acts as command-line glue between tools. It does not replace Jenkins, Ansible, Terraform, or Kubernetes; it can automate steps around them.

## 2. Terminal and File Manipulation

The terminal provides a text-based interface for interacting with the operating system. Commands are entered at the shell prompt and executed by the shell.

| Command | Purpose | Example |
| --- | --- | --- |
| pwd | Print current working directory | pwd |
| ls | List directory contents | ls -la |
| cd | Change directory | cd /var/log |
| mkdir | Create a directory | mkdir scripts |
| touch | Create an empty file or update timestamp | touch check.sh |
| cp | Copy files or directories | cp source.txt backup.txt |
| mv | Move or rename files | mv old.txt new.txt |
| rm | Remove files or directories | rm old.txt |
| cat | Display file contents | cat notes.txt |
| less | Read a file page by page | less /var/log/syslog |
| head | Display the beginning of a file | head -n 10 file.txt |
| tail | Display the end of a file | tail -n 20 file.txt |

Practical examples:

    mkdir -p ~/devops/scripts
    cd ~/devops/scripts
    touch system-info.sh
    ls -la
    cp system-info.sh system-info-backup.sh
    mv system-info-backup.sh backup.sh

Be careful with rm, especially recursive deletion (rm -r) or force (rm -f). Confirm the target path before deleting files. Avoid broad wildcards and elevated privileges unless the impact is understood.

## 3. Man Pages and Command Help

Manual pages explain a command's purpose, syntax, options, and behavior.

    man ls
    man chmod
    man grep

Common navigation keys:
- Space or Page Down: move forward.
- b or Page Up: move backward.
- /word: search forward.
- n: move to the next search match.
- q: quit the manual page.

Other help methods:

    ls --help
    bash --help
    help read
    type cd
    command -v python3

- --help commonly displays a short usage summary for an external command.
- help displays help for Bash built-ins.
- type identifies how the shell interprets a command name.
- command -v checks whether a command can be found through the current shell environment.

Not every command supports the same help options. The manual page is a useful starting point when a command behaves unexpectedly.

## 4. Variables and File Permissions

### Variables

Variables store values that can be reused in a script.

    #!/usr/bin/env bash

    name="DevOps"
    count=3

    echo "Learning $name"
    echo "Practice sessions: $count"

Important points:
- Do not put spaces around = when assigning a shell variable.
- Use $name or the more explicit ${name} form to expand a variable.
- Quote expansions such as "$name" to preserve spaces and prevent unintended word splitting and pathname expansion.
- Variable names are case-sensitive.
- A normal shell variable is available in the current shell. Child commands do not automatically receive it as an environment variable.

    application="booking-api"
    echo "$application"
    export application

export makes a variable available in the environment of subsequently started child processes.

### Reading user input

    #!/usr/bin/env bash
    read -r -p "Enter your name: " name
    printf 'Hello, %s\n' "$name"

read accepts input from the user. The -r option prevents backslashes from being treated as escape characters.

### File permissions

Linux permissions control who can read, write, or execute a file or directory.

| Permission | Meaning for a file | Numeric value |
| --- | --- | --- |
| r | Read file contents | 4 |
| w | Modify file contents | 2 |
| x | Execute the file | 1 |

Permissions are assigned to three classes:
- User (u): the file owner.
- Group (g): users in the file's group.
- Others (o): all other users.

View permissions:

    ls -l

Example:

    -rwxr-xr-- 1 user devops 1200 Dec 29 10:00 check.sh

The first character indicates the file type. The following nine characters represent user, group, and other permissions.

Change permissions symbolically:

    chmod u+x check.sh
    chmod g-w check.sh
    chmod o-r check.sh

Change permissions numerically:

    chmod 755 check.sh
    chmod 644 config.txt

For 755, the owner has read, write, and execute permissions (7), while the group and others have read and execute permissions (5). For 644, the owner has read and write permissions (6), while the group and others have read permission (4).

A script can be run using Bash even when it is not marked executable:

    bash check.sh

To run it directly as an executable file, it normally needs execute permission and a valid interpreter line (shebang), such as #!/usr/bin/env bash.

## 5. Introduction to Scripting and User Input

### Shebang

The first line of a script can identify the interpreter used to execute it.

    #!/usr/bin/env bash

This asks the environment to locate Bash through the current PATH.

### Creating and running a script

Create greeting.sh:

    #!/usr/bin/env bash
    printf 'Welcome to Bash scripting\n'

Run it with Bash:

    bash greeting.sh

Or make it executable and run it directly:

    chmod +x greeting.sh
    ./greeting.sh

The ./ tells the shell to execute the file from the current directory.

### Positional parameters

A script can receive values through command-line arguments.

    #!/usr/bin/env bash
    printf 'Script name: %s\n' "$0"
    printf 'First argument: %s\n' "$1"
    printf 'Second argument: %s\n' "$2"
    printf 'Number of arguments: %s\n' "$#"

Run:

    bash arguments.sh Linux DevOps

| Parameter | Meaning |
| --- | --- |
| $0 | Script name or invocation path |
| $1, $2, ... | First, second, and subsequent arguments |
| $# | Number of positional arguments |
| $@ | All positional arguments; when quoted, each remains a separate value |
| $? | Exit status of the most recently completed command |

Use "$@" when forwarding arguments to another command or function:

    some_command "$@"

Avoid unquoted $@ because values containing spaces may be split into multiple words.

### Validating input

    #!/usr/bin/env bash

    if [[ $# -ne 1 ]]; then
        printf 'Usage: %s <username>\n' "$0" >&2
        exit 1
    fi

    username=$1
    printf 'User supplied: %s\n' "$username"

The redirection >&2 sends the message to standard error. exit 1 ends the script with a non-zero status, conventionally indicating failure.

## 6. Functions and Conditional Statements

### Functions

A function groups commands under a reusable name and helps avoid repeating the same logic.

    #!/usr/bin/env bash

    greet() {
        local name=$1
        printf 'Hello, %s\n' "$name"
    }

    greet "DevOps Engineer"
    greet "Linux Administrator"

The local keyword limits a variable's scope to the function.

A function can receive arguments through positional parameters such as $1 and $2. A function's return status is an exit status, not a general-purpose way to return text or arbitrary data. Use standard output when a function needs to produce text.

    get_app_name() {
        printf '%s\n' "booking-api"
    }

    app_name=$(get_app_name)
    printf 'Application: %s\n' "$app_name"

### if, elif, and else

Conditional statements allow a script to choose which commands to run based on a test.

    #!/usr/bin/env bash

    read -r -p "Enter a number: " number

    if [[ $number -gt 0 ]]; then
        echo "Positive number"
    elif [[ $number -lt 0 ]]; then
        echo "Negative number"
    else
        echo "Zero"
    fi

Common numeric comparison operators used with [[ ... ]]:

| Operator | Meaning |
| --- | --- |
| -eq | Equal |
| -ne | Not equal |
| -gt | Greater than |
| -ge | Greater than or equal |
| -lt | Less than |
| -le | Less than or equal |

String and file tests:

    [[ "$name" == "admin" ]]   # String equality
    [[ -n "$name" ]]           # String is not empty
    [[ -z "$name" ]]           # String is empty
    [[ -f "$file" ]]           # Regular file exists
    [[ -d "$directory" ]]      # Directory exists
    [[ -r "$file" ]]           # File is readable
    [[ -w "$file" ]]           # File is writable
    [[ -x "$file" ]]           # File is executable

Use [[ ... ]] for Bash conditional tests. It is generally safer and more expressive than the older single-bracket [ ... ] form.

### Combining conditions

    if [[ -f "$file" && -r "$file" ]]; then
        echo "File exists and is readable"
    fi

    if [[ "$environment" == "dev" || "$environment" == "test" ]]; then
        echo "Non-production environment"
    fi

&& means both conditions must be true. || means at least one condition must be true.

## 7. Loops and Input/Output

Loops repeat commands. They are useful for processing lists, checking multiple services, or performing the same operation on several files.

### for loop

    #!/usr/bin/env bash

    for environment in dev test staging; do
        printf 'Checking %s environment\n' "$environment"
    done

Loop through files safely using a glob:

    for file in ./*.log; do
        [[ -e "$file" ]] || continue
        printf 'Log file: %s\n' "$file"
    done

The existence check avoids treating an unmatched glob pattern as an actual filename when the shell's default glob behavior is in effect.

### C-style for loop

    for ((i = 1; i <= 5; i++)); do
        echo "$i"
    done

### while loop

A while loop continues as long as its condition succeeds.

    count=1
    while [[ $count -le 5 ]]; do
        echo "$count"
        ((count += 1))
    done

### until loop

An until loop continues until its condition becomes true.

    count=1
    until [[ $count -gt 5 ]]; do
        echo "$count"
        ((count += 1))
    done

### break and continue

- break exits the current loop.
- continue skips the remaining commands in the current iteration and starts the next iteration.

    for number in 1 2 3 4 5; do
        [[ $number -eq 3 ]] && continue
        [[ $number -eq 5 ]] && break
        echo "$number"
    done

### Standard input, output, and error

A process commonly uses three standard streams:

| Stream | File descriptor | Purpose |
| --- | --- | --- |
| Standard input (stdin) | 0 | Input to a command |
| Standard output (stdout) | 1 | Normal command output |
| Standard error (stderr) | 2 | Error and diagnostic output |

### Output redirection

    echo "Deployment started" > deployment.log
    echo "Another message" >> deployment.log

- > writes output to a file, replacing its previous contents.
- >> appends output to a file.

Redirect standard error:

    some_command 2> error.log

Redirect both standard output and standard error to the same file:

    some_command > command.log 2>&1

Discard output:

    some_command >/dev/null 2>&1

### Pipes

A pipe (|) sends the standard output of one command to the standard input of another command.

    ps aux | grep nginx
    grep -i "error" application.log | wc -l

Pipelines combine small command-line utilities to inspect system information and logs.

## 8. Case Statements and Arrays

### case statement

A case statement compares a value against patterns and executes the matching block.

    #!/usr/bin/env bash

    read -r -p "Choose an environment (dev/test/prod): " environment

    case "$environment" in
        dev)
            echo "Development environment selected"
            ;;
        test)
            echo "Testing environment selected"
            ;;
        prod)
            echo "Production environment selected"
            ;;
        *)
            echo "Invalid environment"
            exit 1
            ;;
    esac

- Each pattern ends with ).
- ;; ends a matching branch.
- * is the default pattern.
- esac closes the case statement.

### Arrays

An indexed array stores multiple values under one variable name.

    environments=("dev" "test" "staging" "prod")

Access array elements:

    echo "$@{environments[0]}"
    echo "$@{environments[1]}"

Bash indexed arrays use zero-based indexing, so the first element is at index 0.

Useful array operations:

    # Print all elements
    echo "$@{environments[@]}"

    # Number of elements
    echo "$@{#environments[@]}"

    # Add an element
    environments+=("dr")

    # Loop through each element
    for environment in "$@{environments[@]}"; do
        echo "$environment"
    done

Quote "$@{environments[@]}" when iterating over array elements. This preserves each element as a separate value, including elements that contain spaces.

## 9. IFS, Command Substitution, and Arithmetic

### IFS (Internal Field Separator)

IFS is a shell variable that controls how Bash splits unquoted expansion results and input read by commands such as read.

Its default value contains space, tab, and newline.

A temporary assignment can be used with read to split a comma-separated line:

    #!/usr/bin/env bash

    input="dev,test,staging"
    IFS=',' read -r first second third <<< "$input"

    printf 'First: %s\n' "$first"
    printf 'Second: %s\n' "$second"
    printf 'Third: %s\n' "$third"

The <<< operator supplies a string to a command as standard input (a here-string). The read command assigns the separated fields to the specified variables.

Another example is reading a colon-separated file such as /etc/passwd:

    while IFS=: read -r username password uid gid description home shell; do
        printf 'User: %s, UID: %s, Shell: %s\n' "$username" "$uid" "$shell"
    done < /etc/passwd

Setting IFS=: for the read command tells it to split each input line using the colon delimiter. The IFS assignment is limited to that command.

Avoid changing IFS globally unless necessary. If it must be changed, save and restore its previous value.

### Command substitution

Command substitution captures the output of a command and makes it available as a value.

Preferred syntax:

    current_date=$(date)
    current_user=$(whoami)

    echo "Date: $current_date"
    echo "User: $current_user"

An older backtick-based syntax also exists, but the $(...) form is preferred because it is easier to read and can be nested more clearly.

Command substitution removes trailing newline characters from command output. It captures output, not the command's exit status as a text value.

### Arithmetic expansion

Bash supports integer arithmetic using $(( ... )).

    a=10
    b=5

    sum=$((a + b))
    difference=$((a - b))
    product=$((a * b))
    quotient=$((a / b))
    remainder=$((a % b))

    echo "Sum: $sum"
    echo "Difference: $difference"
    echo "Product: $product"
    echo "Quotient: $quotient"
    echo "Remainder: $remainder"

Increment and decrement:

    count=1
    ((count++))
    ((count--))

Bash arithmetic uses integer values; it does not provide ordinary floating-point calculations.

## 10. Combined Practice Example

This example combines variables, user input, a function, a condition, a case statement, and command substitution.

    #!/usr/bin/env bash

    show_date() {
        date '+%Y-%m-%d'
    }

    read -r -p "Enter application name: " app_name
    read -r -p "Enter environment (dev/test/prod): " environment

    if [[ -z "$app_name" ]]; then
        echo "Application name cannot be empty" >&2
        exit 1
    fi

    case "$environment" in
        dev|test|prod)
            echo "Application: $app_name"
            echo "Environment: $environment"
            echo "Date: $(show_date)"
            ;;
        *)
            echo "Unsupported environment: $environment" >&2
            exit 1
            ;;
    esac

This is a learning example. Before using a script for real deployment work, add the required validation, error handling, logging, and safeguards for the target environment.

## 11. Common Mistakes to Avoid

| Mistake | Better practice |
| --- | --- |
| Writing spaces around variable assignment, such as name = "Linux" | Use name="Linux" |
| Expanding variables without quotes | Prefer "$name" |
| Using $@ without quotes | Use "$@" to preserve argument boundaries |
| Forgetting to validate required arguments | Check $# and validate input |
| Confusing > and >> | Use > to replace and >> to append |
| Forgetting ;; in a case branch | End each branch with ;; |
| Assuming array indexing starts at 1 | Bash indexed arrays start at 0 |
| Changing IFS globally without restoring it | Limit the change to the command or restore the old value |
| Assuming a running process means the application is healthy | Check application behavior or its health endpoint as well |
| Running destructive commands without checking the target | Validate paths and test safely before execution |

## 12. Where These Concepts Fit in DevOps

| Bash concept | Example DevOps use |
| --- | --- |
| Variables | Store an application name, environment, or directory path |
| User input and arguments | Accept a deployment environment or file path |
| File permissions | Make a deployment or maintenance script executable |
| Conditions | Check whether a required file or command exists |
| Functions | Reuse health-check or logging logic |
| Loops | Check several services or process multiple log files |
| Input/output redirection | Save command output and error messages in log files |
| case statements | Select behavior for dev, test, staging, or production |
| Arrays | Store a list of services, directories, or environments |
| IFS | Read delimited input |
| Command substitution | Capture dates, usernames, or command output |
| Arithmetic | Count retries or calculate simple thresholds |

These concepts provide a foundation for scripts supporting Linux administration, CI/CD tasks, application operations, and cloud-hosted workloads.

## 13. Key Takeaways

- Bash can be used interactively in a terminal and for automating repeatable command-line tasks.
- Understanding Linux commands and their manual pages helps when building scripts.
- Variables, input, and command-line arguments allow scripts to work with different values.
- File permissions determine whether a script can be executed directly.
- Functions, conditions, loops, and case statements provide reusable control flow.
- Redirection and pipes help process and capture command output.
- Arrays and IFS help work with collections and delimited input.
- Command substitution captures command output, while arithmetic expansion performs integer calculations.
- Quoting, input validation, and careful handling of destructive commands make scripts more reliable.

These notes cover the Bash foundations studied so far. Topics beyond this scope can be added after learning and reviewing them.
