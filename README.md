pwd
whoami
date
Create a working directory for practice:
mkdir -p ~/LinuxLab
cd ~/LinuxLab
Exercise 1 – Linux Command Line and File System
Q1. Create the required directory structure
Question: Create LinuxLab/College/Students, LinuxLab/College/Faculty, and LinuxLab/College/Labs/Linux inside your home directory.

Answer:
mkdir -p ~/LinuxLab/College/Students
mkdir -p ~/LinuxLab/College/Faculty
mkdir -p ~/LinuxLab/College/Labs/Linux
Verify:
tree ~/LinuxLab
If tree is not installed:
find ~/LinuxLab -type d
Q2. Create text files and add sample content using touch and an editor
Answer:
touch ~/LinuxLab/College/Students/student1.txt
touch ~/LinuxLab/College/Students/student2.txt
touch ~/LinuxLab/College/Students/student3.txt
touch ~/LinuxLab/College/Labs/Linux/commands.txt
touch ~/LinuxLab/College/Labs/Linux/notes.txt
Open a file using Nano:
nano ~/LinuxLab/College/Students/student1.txt
Type sample text, then save with Ctrl+O, press Enter, and exit with Ctrl+X.

Alternative using vi:
vi ~/LinuxLab/College/Students/student1.txt
Press i to insert text. Press Esc, type :wq, and press Enter to save and quit.
Q3. Display current directory, hidden files, and detailed human-readable listing
pwd
ls -a
ls -lh
ls -lah
- pwd: prints the current working directory.
- ls -a: includes hidden files.
- ls -l: long/detailed listing.
- -h: human-readable file sizes.
- -lah: combines all three options.
Q4. Copy, rename, and move a file
Answer:
cp ~/LinuxLab/College/Students/student1.txt ~/LinuxLab/College/Labs/Linux/
mv ~/LinuxLab/College/Labs/Linux/student1.txt ~/LinuxLab/College/Labs/Linux/copied_student.txt
mv ~/LinuxLab/College/Labs/Linux/copied_student.txt ~/LinuxLab/College/Faculty/
Verify:
ls -l ~/LinuxLab/College/Labs/Linux
ls -l ~/LinuxLab/College/Faculty
- cp SOURCE DESTINATION: copies a file.
- mv OLD NEW: renames a file when the destination is a new name.
- mv FILE DIRECTORY/: moves a file.
Q5. Create and display a hidden file
touch ~/LinuxLab/College/Labs/Linux/.labnotes
ls -la ~/LinuxLab/College/Labs/Linux
A filename beginning with . is hidden from the normal ls listing. Use ls -a or ls -la to display it.
Q6. Display first five lines, last three lines, and complete file
head -n 5 ~/LinuxLab/College/Students/student1.txt
tail -n 3 ~/LinuxLab/College/Students/student1.txt
cat ~/LinuxLab/College/Students/student1.txt
Q7. Display file properties, file type, and total directory size
stat ~/LinuxLab/College/Students/student1.txt
file ~/LinuxLab/College/Students/student1.txt
du -sh ~/LinuxLab
- stat: displays file metadata such as size, permissions, and timestamps.
- file: identifies the file type.
- du -sh: displays the total disk usage in a human-readable summary.
Q8. Append two lines and count lines
Append without replacing existing content:
echo "This is the appended line 1." >> ~/LinuxLab/College/Students/student1.txt
echo "This is the appended line 2." >> ~/LinuxLab/College/Students/student1.txt
Count lines:
wc -l ~/LinuxLab/College/Students/student1.txt
Important: > overwrites a file; >> appends to it.
Exercise 2 – Redirection, Pipes, grep, Regular Expressions and sed
Q1. Create an access log with at least 15 entries
Answer: The following creates 15 sample entries with INFO, WARNING, ERROR, DEBUG, mixed case, dates, and SUCCESS endings.
cat > access.log <<'EOF'
2026-12-01 09:00:01 INFO User login SUCCESS
2026-12-01 09:05:10 WARNING Disk space is low
2026-12-01 09:10:22 ERROR Database connection failed
2026-12-01 09:15:30 debug Cache refreshed
2026-12-01 09:20:40 INFO File uploaded SUCCESS
2026-12-01 09:25:50 error Payment service unavailable
2026-12-01 09:30:00 WARNING High memory usage
2026-12-01 09:35:10 DEBUG Background task started
2026-12-01 09:40:20 INFO Backup completed SUCCESS
2026-12-01 09:45:30 Error Invalid password
2026-12-01 09:50:40 WARNING Response time increased
2026-12-01 09:55:50 INFO User logout SUCCESS
2026-12-01 10:00:00 DEBUG Temporary file removed
2026-12-01 10:05:10 ERROR Server timeout
2026-12-01 10:10:20 info Health check SUCCESS
EOF
Verify:
cat access.log
wc -l access.log
Q2. Display ERROR entries ignoring case, show line numbers, and count matches
grep -i "error" access.log
grep -in "error" access.log
grep -ic "error" access.log
- -i: case-insensitive matching.
- -n: displays matching line numbers.
- -c: displays the number of matching lines.
Q3. Display lines that do not contain DEBUG and save them
grep -iv "DEBUG" access.log
grep -iv "DEBUG" access.log > clean.log
cat clean.log
-v inverts the match, so matching lines are excluded.
Q4. Match lines beginning with a date and lines ending in SUCCESS
grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' access.log
grep -E 'SUCCESS$' access.log
- ^: beginning of line.
- $: end of line.
- [0-9]{4}: exactly four digits.
- -E: extended regular expressions.
Q5. Create students.txt with at least six records and a duplicate
cat > students.txt <<'EOF'
101:Asha:85
102:Ravi:72
103:Neha:91
104:Karan:68
105:Meera:79
103:Neha:91
106:Arjun:88
EOF
The record format is RollNo:Name:Marks.
Q6. Extract names, sort by marks numerically, remove duplicates, and count records
Extract names:
cut -d ':' -f 2 students.txt
Sort records by the third field (marks), numerically:
sort -t ':' -k3,3n students.txt
Remove duplicate complete records:
sort students.txt | uniq
Count records:
wc -l students.txt
Count unique complete records:
sort students.txt | uniq | wc -l
Note: uniq removes adjacent duplicate lines. Sorting first ensures identical records become adjacent.
Q7. Replace a name with sed and display only the first three lines
Replace Ravi with Rahul in the output only:
sed 's/Ravi/Rahul/' students.txt
Save the changed output to another file:
sed 's/Ravi/Rahul/' students.txt > students_updated.txt
Display the first three lines without changing the original:
sed -n '1,3p' students.txt
Q8. Demonstrate output, append, error redirection, and pipes
Output redirection (creates or overwrites):
ls -l > listing.txt
Append redirection:
date >> listing.txt
Error redirection:
ls missing_file 2> error.txt
Pipe:
cat access.log | grep -i error
Save piped output:
cat access.log | grep -i error > errors.txt
Useful redirection symbols:
Symbol	Meaning
>	Redirect standard output; overwrite destination
>>	Redirect standard output; append
2>	Redirect standard error
&>	Redirect standard output and error in Bash
`	`


Exercise 3 – Users, Groups, Permissions and ACL
These tasks change system users and permissions. Use a Linux account with sudo privileges. Do not use a real account password for a lab demonstration.

Q1. Create group and user; set password; verify UID, GID, and groups
sudo groupadd labteam
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
sudo usermod -aG labteam labuser
Verify:
id labuser
groups labuser
getent passwd labuser
getent group labteam
If the group already exists, groupadd may report that it exists; check it with getent group labteam.
Q2. Set file permissions: owner read/write, group and others read-only
touch shared.txt
chmod 644 shared.txt
ls -l shared.txt
Expected permission string:
-rw-r--r--
Meaning:
- Owner: rw- (read and write).
- Group: r-- (read only).
- Others: r-- (read only).
Numeric permissions: 6 = 4+2 = read+write; 4 = read.
Q3. Create and execute a script with owner rwx and group/others r-x
cat > runme.sh <<'EOF'
#!/bin/bash
echo "Linux practical script executed"
EOF

chmod 755 runme.sh
ls -l runme.sh
./runme.sh
Expected permission string:
-rwxr-xr-x
Q4. Change group ownership to labteam
sudo chgrp labteam shared.txt
ls -l shared.txt
Alternative:
sudo chown :labteam shared.txt
Q5. Grant labuser read and write access using ACL
sudo setfacl -m u:labuser:rw shared.txt
getfacl shared.txt
setfacl -m modifies an ACL entry. u:labuser:rw grants the named user read and write access.
Q6. Remove the ACL entry for labuser
sudo setfacl -x u:labuser shared.txt
getfacl shared.txt
Q7. Set a default ACL on a directory and verify inheritance
mkdir acl_directory
sudo setfacl -m d:u:labuser:rwX acl_directory
getfacl acl_directory
touch acl_directory/newfile.txt
getfacl acl_directory/newfile.txt
- d: specifies a default ACL on the directory.
- New files and directories created inside inherit applicable default ACL entries.
- X grants execute/search conditionally (for directories or files that already have execute permission).
Q8. Demonstrate directory execute permission without directory listing permission
A directory's x permission allows traversal/search when the name of an item is already known. Its r permission allows listing directory entries.

Create a test directory and known file:
sudo mkdir -p /tmp/acl_demo
echo "Known file content" | sudo tee /tmp/acl_demo/known.txt
sudo chown root:labteam /tmp/acl_demo
sudo chown root:labteam /tmp/acl_demo/known.txt
sudo chmod 710 /tmp/acl_demo
sudo chmod 640 /tmp/acl_demo/known.txt
The directory mode 710 gives owner rwx, group --x, and others ---. A member of labteam can traverse the directory when the filename is known, but cannot list its contents.

Test as labuser:
sudo -u labuser cat /tmp/acl_demo/known.txt
sudo -u labuser ls /tmp/acl_demo
The cat command should be allowed; listing should fail because the group lacks directory read permission. If your lab setup differs, check group membership and directory/file permissions.
Exercise 4 – Shell Environment, Variables, Wildcards and Metacharacters
Q1. Display shell, username, home, hostname, and PATH; save output
{
  echo "Shell: $SHELL"
  echo "Username: $USER"
  echo "Home: $HOME"
  echo "Hostname: $(hostname)"
  echo "PATH: $PATH"
} > system_info.txt

cat system_info.txt
Q2. Locate bash, ls, grep, and python3 using which
which bash
which ls
which grep
which python3
echo "$PATH"
To display the directory containing ls:
dirname "$(which ls)"
which searches directories listed in PATH for an executable command.
Q3. Read first, middle, and last names and display a greeting
read -p "Enter first name: " fname
read -p "Enter middle name: " mname
read -p "Enter last name: " lname
echo "Hello, $fname $mname $lname!"
Q4. Display and temporarily change PS1; restore it
old_ps1="$PS1"
echo "$PS1"
PS1='\u:\w\$ '
The prompt now shows username (\u) and working directory (\w). Restore:
PS1="$old_ps1"
Q5. Set PS2 and demonstrate the secondary prompt
old_ps2="$PS2"
PS2="Continue> "
echo "This is line one
and this is line two"
PS2="$old_ps2"
PS2 is the secondary prompt displayed when Bash expects the continuation of an incomplete command, such as an unfinished quote or a command continued across lines.
Q6. Create files and use wildcard patterns
touch file1.txt file2.txt file3.log app.sh test.sh
All .txt files:
ls *.txt
A single-character match:
ls file?.txt
A character range:
ls file[1-3].txt
- *: matches zero or more characters.
- ?: matches exactly one character.
- [1-3]: matches one character from the specified range.
Q7. Demonstrate ;, &&, ||, pipe, and redirection
pwd; date
mkdir demo_dir && echo "Directory created"
cd missing_dir || echo "Could not change directory"
ls -l | less
cat < students.txt
ls > output.txt
date >> output.txt
- ;: runs the next command regardless of the previous command's success.
- &&: runs the next command only if the previous command succeeds.
- ||: runs the next command only if the previous command fails.
- |: passes output to another command.
Q8. Demonstrate single, double, and unquoted variables containing spaces
name="Jahnavi Bohra"

echo '$name'
echo "$name"
echo $name
- Single quotes preserve the literal text; $name is not expanded.
- Double quotes expand variables and preserve the value as one quoted string.
- Unquoted expansion performs word splitting and pathname expansion; spaces can separate the value into multiple words.
Exercise 5 – Bash Scripting: Input, Arguments, Decisions and Arithmetic
For each script: create it with nano filename.sh or a here-document, save it, make it executable using chmod +x filename.sh, and run it with ./filename.sh.
Q1. hello.sh – Read a name and display a welcome message
#!/bin/bash
read -p "Enter your name: " name
echo "Welcome, $name!"
Run:
chmod +x hello.sh
./hello.sh
Q2. sum.sh – Arithmetic on two command-line arguments
#!/bin/bash

if [ "$#" -ne 2 ]; then
    echo "Usage: $0 num1 num2"
    exit 1
fi

a=$1
b=$2

echo "Sum: $((a + b))"
echo "Difference: $((a - b))"
echo "Product: $((a * b))"

if [ "$b" -eq 0 ]; then
    echo "Quotient: Cannot divide by zero"
    echo "Remainder: Cannot divide by zero"
else
    echo "Quotient: $((a / b))"
    echo "Remainder: $((a % b))"
fi
Run:
chmod +x sum.sh
./sum.sh 20 6
Q3. grade.sh – Assign grade according to marks
#!/bin/bash

marks=$1

if ! [[ "$marks" =~ ^[0-9]+$ ]] || [ "$marks" -lt 0 ] || [ "$marks" -gt 100 ]; then
    echo "Invalid marks. Enter a value from 0 to 100."
elif [ "$marks" -ge 90 ]; then
    echo "Grade A"
elif [ "$marks" -ge 80 ]; then
    echo "Grade B"
elif [ "$marks" -ge 70 ]; then
    echo "Grade C"
elif [ "$marks" -ge 60 ]; then
    echo "Grade D"
else
    echo "Grade F"
fi
Run:
chmod +x grade.sh
./grade.sh 85
Q4. even_odd.sh – Check whether an integer is even or odd
#!/bin/bash

if [ "$#" -ne 1 ] || ! [[ "$1" =~ ^-?[0-9]+$ ]]; then
    echo "Usage: $0 integer"
    exit 1
fi

if [ $(( $1 % 2 )) -eq 0 ]; then
    echo "$1 is even"
else
    echo "$1 is odd"
fi
Run:
chmod +x even_odd.sh
./even_odd.sh 17
Q5. calculator.sh – Menu-driven calculator using case
#!/bin/bash

read -p "Enter first number: " a
read -p "Enter second number: " b

echo "1. Addition"
echo "2. Subtraction"
echo "3. Multiplication"
echo "4. Division"
read -p "Choose an option: " choice

case "$choice" in
    1) echo "Result: $((a + b))" ;;
    2) echo "Result: $((a - b))" ;;
    3) echo "Result: $((a * b))" ;;
    4)
        if [ "$b" -eq 0 ]; then
            echo "Cannot divide by zero"
        else
            echo "Result: $((a / b))"
        fi
        ;;
    *) echo "Invalid choice" ;;
esac
Run:
chmod +x calculator.sh
./calculator.sh
This uses integer arithmetic in Bash.
Q6. factorial.sh – Calculate factorial using a loop
#!/bin/bash

n=$1

if ! [[ "$n" =~ ^[0-9]+$ ]]; then
    echo "Enter a non-negative integer"
    exit 1
fi

fact=1
for ((i=1; i<=n; i++)); do
    fact=$((fact * i))
done

echo "Factorial of $n = $fact"
Run:
chmod +x factorial.sh
./factorial.sh 5
Output: Factorial of 5 = 120.
Q7. table.sh – Multiplication table from 1 to 10
#!/bin/bash

n=$1

for ((i=1; i<=10; i++)); do
    echo "$n x $i = $((n * i))"
done
Run:
chmod +x table.sh
./table.sh 7
Q8. Make scripts executable and execute them
chmod +x hello.sh sum.sh grade.sh even_odd.sh calculator.sh factorial.sh table.sh
ls -l *.sh
./hello.sh
./sum.sh 20 6
./grade.sh 85
./even_odd.sh 17
./calculator.sh
./factorial.sh 5
./table.sh 7
Exercise 6 – Bash Scripting: Loops, Files and Text Processing
Q1. file_check.sh – Check file properties
#!/bin/bash

path=$1

if [ -z "$path" ]; then
    echo "Usage: $0 filename"
    exit 1
fi

if [ -e "$path" ]; then echo "Exists"; else echo "Does not exist"; fi
if [ -f "$path" ]; then echo "Regular file"; fi
if [ -d "$path" ]; then echo "Directory"; fi
if [ -r "$path" ]; then echo "Readable"; fi
if [ -w "$path" ]; then echo "Writable"; fi
if [ -x "$path" ]; then echo "Executable"; fi
Run:
chmod +x file_check.sh
./file_check.sh students.txt
Useful file test operators:
- -e: path exists.
- -f: regular file.
- -d: directory.
- -r: readable.
- -w: writable.
- -x: executable/searchable.
Q2. file_count.sh – Count regular files recursively
#!/bin/bash

dir=$1

if [ ! -d "$dir" ]; then
    echo "Directory does not exist"
    exit 1
fi

count=$(find "$dir" -type f | wc -l)
echo "Number of regular files: $count"
Run:
chmod +x file_count.sh
./file_count.sh ~/LinuxLab
Q3. backup.sh – Create a compressed .tar.gz backup in home
#!/bin/bash

dir=$1

if [ ! -d "$dir" ]; then
    echo "Source directory does not exist"
    exit 1
fi

name=$(basename "$dir")
archive="$HOME/${name}_backup_$(date +%Y%m%d_%H%M%S).tar.gz"

tar -czf "$archive" -C "$(dirname "$dir")" "$name"

if [ $? -eq 0 ]; then
    echo "Backup created: $archive"
else
    echo "Backup failed"
    exit 1
fi
Run:
chmod +x backup.sh
./backup.sh ~/LinuxLab
ls -lh ~/*_backup_*.tar.gz
- tar: archive utility.
- -c: create archive.
- -z: gzip compression.
- -f: archive filename.
- -C: change directory before adding the selected path.
Q4. search.sh – Search recursively and display filenames, line numbers, and matches
#!/bin/bash

word=$1
dir=$2

if [ -z "$word" ] || [ ! -d "$dir" ]; then
    echo "Usage: $0 word directory"
    exit 1
fi

grep -rn -- "$word" "$dir"
Run:
chmod +x search.sh
./search.sh Linux ~/LinuxLab
- -r: recursive search.
- -n: show line numbers.
- -H: show filenames (normally shown for recursive searches).
- -i: optional case-insensitive search.
Q5. sum_numbers.sh – Sum integers from 1 to N using while
#!/bin/bash

n=$1

if ! [[ "$n" =~ ^[0-9]+$ ]] || [ "$n" -lt 1 ]; then
    echo "Enter a positive integer"
    exit 1
fi

i=1
sum=0

while [ "$i" -le "$n" ]; do
    sum=$((sum + i))
    i=$((i + 1))
done

echo "Sum from 1 to $n = $sum"
Run:
chmod +x sum_numbers.sh
./sum_numbers.sh 10
Output: Sum from 1 to 10 = 55.
Q6. prime.sh – Check whether an integer is prime
#!/bin/bash

n=$1

if ! [[ "$n" =~ ^[0-9]+$ ]] || [ "$n" -lt 2 ]; then
    echo "$n is not prime"
    exit 0
fi

is_prime=1

for ((i=2; i*i<=n; i++)); do
    if [ $((n % i)) -eq 0 ]; then
        is_prime=0
        break
    fi
done

if [ "$is_prime" -eq 1 ]; then
    echo "$n is prime"
else
    echo "$n is not prime"
fi
Run:
chmod +x prime.sh
./prime.sh 17
Q7. Read N student names and marks; calculate total, average, highest, and lowest
#!/bin/bash

read -p "Enter number of students: " n

if ! [[ "$n" =~ ^[0-9]+$ ]] || [ "$n" -lt 1 ]; then
    echo "Enter a positive number"
    exit 1
fi

total=0
highest=-1
lowest=101

for ((i=1; i<=n; i++)); do
    read -p "Enter student $i name: " name
    read -p "Enter marks for $name: " marks

    if ! [[ "$marks" =~ ^[0-9]+$ ]] || [ "$marks" -lt 0 ] || [ "$marks" -gt 100 ]; then
        echo "Invalid marks"
        exit 1
    fi

    total=$((total + marks))

    if [ "$marks" -gt "$highest" ]; then
        highest=$marks
    fi

    if [ "$marks" -lt "$lowest" ]; then
        lowest=$marks
    fi
done

average=$((total / n))

echo "Total marks: $total"
echo "Average marks: $average"
echo "Highest marks: $highest"
echo "Lowest marks: $lowest"
Run:
chmod +x student_marks.sh
./student_marks.sh
This version reports an integer average because Bash arithmetic is integer-based.
Q8. Display date/time with a greeting based on the hour
#!/bin/bash

hour=$(date +%H)

echo "Current date: $(date +%Y-%m-%d)"
echo "Current time: $(date +%H:%M:%S)"

if [ "$hour" -lt 12 ]; then
    echo "Good morning!"
elif [ "$hour" -lt 17 ]; then
    echo "Good afternoon!"
else
    echo "Good evening!"
fi
Run:
chmod +x greeting.sh
./greeting.sh
Extra course-based Linux questions and short answers
These are concise revision questions based on the Linux course topics. They are not additional tasks from the six-exercise lab sheet.
1. What is Linux?
   Linux is an operating-system kernel used as the core of many operating systems and distributions.
2. Who created the Linux kernel and when?
   Linus Torvalds began developing the Linux kernel in 1991.
3. What is GNU?
   GNU is a free-software project initiated by Richard Stallman in 1984.
4. What is the kernel?
   The kernel is the core of the operating system. It manages hardware resources and provides services to programs.
5. What is a Linux distribution?
   A distribution combines the Linux kernel with system software, tools, and applications.
6. What is a shell?
   A shell is a command interpreter that accepts user commands and runs programs.
7. What is the difference between CLI and GUI?
   CLI uses text commands; GUI uses graphical elements such as windows, icons, and menus.
8. What is a system call?
   A system call is an interface through which a user program requests a service from the kernel.
9. What is the root directory?
   / is the top-level directory in the Linux filesystem hierarchy.
10. What is the home directory?
    A user's personal directory, commonly represented by ~.
11. What is an absolute path?
    A path beginning from /, such as /home/user/docs/file.txt.
12. What is a relative path?
    A path interpreted from the current working directory.
13. What do ., .., /, and ~ represent?
    Current directory, parent directory, root directory, and user's home directory, respectively.
14. What is the purpose of man?
    It displays the manual page for a command. Press q to quit.
15. What is the purpose of which?
    It locates the executable command found through the directories in PATH.
16. What is PATH?
    An environment variable containing directories searched by the shell for executable commands.
17. What is the difference between su and sudo?
    su switches to another user account; sudo runs a command with another user's privileges, subject to policy.
18. What is the difference between > and >>?
    > overwrites the destination; >> appends to it.
19. What is a pipe?
    | sends the standard output of one command to the standard input of another.
20. What does grep do?
    It searches input for lines matching a pattern.
21. What does find do?
    It searches for files and directories in a directory hierarchy.
22. What does locate do?
    It searches a prebuilt filename database; results may depend on when that database was last updated.
23. What is the purpose of sort?
    It sorts lines of text. Use -n for numeric sorting.
24. What does diff do?
    It compares files and reports their differences.
25. What is a hard link?
    A directory entry referring to the same inode as another filename.
26. What is a symbolic link?
    A special file that stores a path reference to another file or directory.
27. What are the three basic Linux permissions?
    Read (r), write (w), and execute (x).
28. What do permission values 4, 2, and 1 mean?
    Read, write, and execute, respectively.
29. What does chmod 755 file mean?
    Owner gets rwx; group and others get r-x.
30. What does chmod 644 file mean?
    Owner gets rw-; group and others get r--.
31. What is the purpose of chown?
    It changes the owner and optionally the group of a file.
32. What is the purpose of chgrp?
    It changes a file's group ownership.
33. What is ACL?
    Access Control Lists provide more specific permissions for named users and groups beyond the basic owner/group/other permission classes.
34. Which commands inspect and modify ACLs?
    getfacl displays ACLs; setfacl modifies them.
35. What is a default ACL?
    An ACL attached to a directory that can be inherited by newly created items inside it.
36. What is a shell script?
    A file containing commands to be interpreted and executed by a shell.
37. What is a shebang?
    The first line such as #!/bin/bash, which specifies the interpreter.
38. How do you execute a script?
    Give it execute permission with chmod +x script.sh, then run ./script.sh.
39. What is the difference between $1 and $#?
    $1 is the first command-line argument; $# is the number of arguments.
40. What does $? represent?
    The exit status of the most recently executed command. Zero generally indicates success.
41. What does $(( )) do?
    It performs integer arithmetic in Bash.
42. What is the purpose of case?
    It selects a command branch based on matching a value against patterns.
43. What is the purpose of while?
    It repeats commands while a condition remains true.
44. What is the purpose of for?
    It repeats commands for each item in a list or through a specified loop sequence.
45. What is the purpose of tar?
    It creates and extracts archive files. tar -czf creates a gzip-compressed archive.
46. What is the purpose of ps?
    It displays information about running processes.
47. What does top do?
    It displays a live, updating view of processes and system resource usage.
48. What is a PID?
    A process identifier assigned to a running process.
49. What does kill do?
    It sends a signal to a process, commonly to request termination.
50. What is the difference between foreground and background execution?
    A foreground process runs attached to the current terminal; a background process can run without occupying the terminal prompt.
Last-minute practical command checklist
# Navigation and directories
pwd
ls -lah
cd ..
mkdir -p dir/subdir
find . -type d

# Files
touch file.txt
cat file.txt
head -n 5 file.txt
tail -n 3 file.txt
cp source.txt destination.txt
mv old.txt new.txt
rm file.txt
stat file.txt
file file.txt
du -sh directory

# Search and text processing
grep -in "error" access.log
grep -iv "debug" access.log
grep -E '^2026-[0-9]{2}-[0-9]{2}' access.log
cut -d ':' -f 2 students.txt
sort -t ':' -k3,3n students.txt
sort students.txt | uniq
wc -l students.txt
sed 's/old/new/' file.txt
sed -n '1,3p' file.txt

# Permissions and ACL
chmod 644 file.txt
chmod 755 script.sh
chown user:group file.txt
chgrp group file.txt
getfacl file.txt
setfacl -m u:username:rw file.txt
setfacl -x u:username file.txt

# Environment
echo "$SHELL"
echo "$USER"
echo "$HOME"
echo "$PATH"
which bash
hostname
date

# Scripts
chmod +x script.sh
./script.sh
./script.sh arg1 arg2

# Archive
tar -czf backup.tar.gz directory/
tar -xzf backup.tar.gz
Important practical reminders
- Check your current directory with pwd before creating or moving files.
- Use mkdir -p when creating nested directories.
- Use >> when appending; > replaces existing content.
- Quote variables in scripts, for example "$dir", especially when paths may contain spaces.
- Make scripts executable before running them: chmod +x script.sh.
- Run a script in the current directory as ./script.sh.
- For ACL tasks, verify every change with getfacl.
- For permission tasks, verify with ls -l.
- For file-count and search tasks, use find and grep with the requested options.
