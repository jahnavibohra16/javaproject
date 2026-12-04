
Q1. Create the required directory structure.

ANSWER:

mkdir -p ~/LinuxLab/College/Students
mkdir -p ~/LinuxLab/College/Faculty
mkdir -p ~/LinuxLab/College/Labs/Linux

Verify:
find ~/LinuxLab -type d

Q2. Create at least three text files in Students and two in Linux.

ANSWER:

touch ~/LinuxLab/College/Students/student1.txt
touch ~/LinuxLab/College/Students/student2.txt
touch ~/LinuxLab/College/Students/student3.txt
touch ~/LinuxLab/College/Labs/Linux/commands.txt
touch ~/LinuxLab/College/Labs/Linux/notes.txt

Add content using Nano:

nano ~/LinuxLab/College/Students/student1.txt

Save using Ctrl+O, press Enter, and exit using Ctrl+X.

Using Vi:

vi student1.txt

Press i to insert text.
Press Esc.
Type :wq and press Enter to save and exit.

Q3. Display the current directory, hidden files and detailed listing.

ANSWER:

pwd
ls -a
ls -l
ls -lh
ls -lah

pwd       - Displays current working directory.
ls -a     - Displays hidden files.
ls -l     - Displays detailed listing.
ls -lh    - Displays human-readable file sizes.
ls -lah   - Combines all options.

Q4. Copy a file, rename it and move it to Faculty.

ANSWER:

cp ~/LinuxLab/College/Students/student1.txt ~/LinuxLab/College/Labs/Linux/

mv ~/LinuxLab/College/Labs/Linux/student1.txt ~/LinuxLab/College/Labs/Linux/copied_student.txt

mv ~/LinuxLab/College/Labs/Linux/copied_student.txt ~/LinuxLab/College/Faculty/

Verify:

ls -l ~/LinuxLab/College/Labs/Linux
ls -l ~/LinuxLab/College/Faculty

Q5. Create a hidden file named .labnotes.

ANSWER:

touch ~/LinuxLab/College/Labs/Linux/.labnotes
ls -la ~/LinuxLab/College/Labs/Linux

Files beginning with a dot are hidden. Use ls -a to display them.

Q6. Display the first five lines, last three lines and complete contents of a file.

ANSWER:

head -n 5 student1.txt
tail -n 3 student1.txt
cat student1.txt

Q7. Display file properties, file type and total directory size.

ANSWER:

stat student1.txt
file student1.txt
du -sh ~/LinuxLab

stat    - Displays file metadata.
file    - Identifies file type.
du -sh  - Displays directory size in human-readable format.

Q8. Append two lines without deleting existing content and count lines.

ANSWER:

echo "First appended line" >> student1.txt
echo "Second appended line" >> student1.txt

wc -l student1.txt

IMPORTANT:
>   Overwrites existing content.
>>  Appends content.

Q1. Create an access.log file containing at least 15 entries.

ANSWER:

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

Q2. Display ERROR entries case-insensitively, with line numbers and count.

ANSWER:

grep -i "error" access.log
grep -in "error" access.log
grep -ic "error" access.log

-i  Case-insensitive search.
-n  Displays line numbers.
-c  Counts matching lines.

Q3. Display lines not containing DEBUG and save them to clean.log.

ANSWER:

grep -iv "DEBUG" access.log
grep -iv "DEBUG" access.log > clean.log
cat clean.log

-v inverts the match.

Q4. Display lines beginning with a date in YYYY-MM-DD format.

ANSWER:

grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}' access.log

Display lines ending with SUCCESS:

grep -E 'SUCCESS$' access.log

^       Beginning of line.
$       End of line.
[0-9]   Any digit.
{4}     Exactly four occurrences.
-E      Extended regular expressions.

Q5. Create students.txt with at least six records and one duplicate.

ANSWER:

cat > students.txt <<'EOF'
101:Asha:85
102:Ravi:72
103:Neha:91
104:Karan:68
105:Meera:79
103:Neha:91
106:Arjun:88
EOF

Format: RollNo:Name:Marks

Q6. Extract names, sort by marks, remove duplicates and count records.

ANSWER:

Extract names:

cut -d ':' -f 2 students.txt

Sort by marks numerically:

sort -t ':' -k3,3n students.txt

Remove duplicate records:

sort students.txt | uniq

Count records:

wc -l students.txt

Count unique records:

sort students.txt | uniq | wc -l

cut   Extracts selected fields.
-d    Specifies delimiter.
-f    Specifies field number.
sort  Sorts lines.
-n    Numeric sorting.
uniq  Removes adjacent duplicate lines.

Q7. Replace a name using sed and display the first three lines.

ANSWER:

Replace Ravi with Rahul:

sed 's/Ravi/Rahul/' students.txt

Save modified output to another file:

sed 's/Ravi/Rahul/' students.txt > students_updated.txt

Display first three lines without modifying the original:

sed -n '1,3p' students.txt

Q8. Demonstrate output redirection, append redirection, error redirection and pipes.

ANSWER:

Output redirection:

ls -l > listing.txt

Append redirection:

date >> listing.txt

Error redirection:

ls missing_file 2> error.txt

Pipe:

cat access.log | grep -i error

Save piped output:

cat access.log | grep -i error > errors.txt

REDIRECTION SYMBOLS:

>    Redirects output and overwrites.
>>   Redirects output and appends.
2>   Redirects error output.
&>   Redirects standard output and error.
|    Sends output to another command.



Q1. Create a group labteam and user labuser. Set password and verify UID, GID and groups.

ANSWER:

sudo groupadd labteam
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
sudo usermod -aG labteam labuser

Verify:

id labuser
groups labuser
getent passwd labuser
getent group labteam

Q2. Set permissions so that owner has read/write and group/others have read-only access.

ANSWER:

touch shared.txt
chmod 644 shared.txt
ls -l shared.txt

Expected permission:

-rw-r--r--

Permission values:

4 = Read
2 = Write
1 = Execute

6 = Read + Write
7 = Read + Write + Execute
5 = Read + Execute

644 means:
Owner: Read and Write.
Group: Read only.
Others: Read only.

Q3. Create runme.sh with owner rwx and group/others r-x permissions. Execute it.

ANSWER:

cat > runme.sh <<'EOF'
#!/bin/bash
echo "Linux practical script executed"
EOF

chmod 755 runme.sh
ls -l runme.sh
./runme.sh

Expected permission:

-rwxr-xr-x

Q4. Change group ownership of shared.txt to labteam.

ANSWER:

sudo chgrp labteam shared.txt
ls -l shared.txt

Alternative:

sudo chown :labteam shared.txt

Q5. Grant labuser read and write access using ACL.

ANSWER:

sudo setfacl -m u:labuser:rw shared.txt

Verify:

getfacl shared.txt

Q6. Remove the ACL entry for labuser.

ANSWER:

sudo setfacl -x u:labuser shared.txt

Verify:

getfacl shared.txt

Q7. Set a default ACL on a directory and verify inheritance.

ANSWER:

mkdir acl_directory

sudo setfacl -m d:u:labuser:rwX acl_directory

Verify directory ACL:

getfacl acl_directory

Create a file:

touch acl_directory/newfile.txt

Verify inherited ACL:

getfacl acl_directory/newfile.txt

d: specifies a default ACL.
Default ACL entries can be inherited by newly created items inside the directory.

Q8. Demonstrate directory execute permission without directory listing permission.

ANSWER:

sudo mkdir -p /tmp/acl_demo

echo "Known file content" | sudo tee /tmp/acl_demo/known.txt

sudo chown root:labteam /tmp/acl_demo
sudo chown root:labteam /tmp/acl_demo/known.txt

sudo chmod 710 /tmp/acl_demo
sudo chmod 640 /tmp/acl_demo/known.txt

Test as labuser:

sudo -u labuser cat /tmp/acl_demo/known.txt
sudo -u labuser ls /tmp/acl_demo

Directory permission 710 gives:
Owner: rwx
Group: --x
Others: ---

Execute permission on a directory allows traversal when the filename is known.
Read permission allows listing directory entries.


Q1. Display shell, username, home, hostname and PATH. Save output to system_info.txt.

ANSWER:

{
echo "Shell: $SHELL"
echo "Username: $USER"
echo "Home: $HOME"
echo "Hostname: $(hostname)"
echo "PATH: $PATH"
} > system_info.txt

Display:

cat system_info.txt

Q2. Locate bash, ls, grep and python3 using which.

ANSWER:

which bash
which ls
which grep
which python3

Display PATH:

echo "$PATH"

Display directory containing ls:

dirname "$(which ls)"

Q3. Read first, middle and last names and display a greeting.

ANSWER:

read -p "Enter first name: " fname
read -p "Enter middle name: " mname
read -p "Enter last name: " lname

echo "Hello, $fname $mname $lname!"

Q4. Display and temporarily change PS1. Restore it afterwards.

ANSWER:

old_ps1="$PS1"

echo "$PS1"

PS1='\u:\w\$ '

Restore:

PS1="$old_ps1"

\u displays username.
\w displays current working directory.
\$ displays $ for normal users and # for root.

Q5. Set PS2 and demonstrate the secondary prompt.

ANSWER:

old_ps2="$PS2"

PS2="Continue> "

echo "This is line one
and this is line two"

Restore:

PS2="$old_ps2"

PS2 is displayed when Bash expects continuation of an incomplete command.

Q6. Create files and demonstrate wildcards.

ANSWER:

touch file1.txt file2.txt file3.log app.sh test.sh

All txt files:

ls *.txt

Single-character match:

ls file?.txt

Character range:

ls file[1-3].txt

*       Matches zero or more characters.
?       Matches exactly one character.
[1-3]   Matches one character from the range.

Q7. Demonstrate ;, &&, ||, pipe and redirection.

ANSWER:

pwd; date

mkdir demo_dir && echo "Directory created"

cd missing_dir || echo "Could not change directory"

ls -l | less

cat < students.txt

ls > output.txt

date >> output.txt

;   Runs the next command regardless of success.
&&  Runs next command only if previous succeeds.
||  Runs next command only if previous fails.
|   Sends output to another command.

Q8. Demonstrate single, double and unquoted variables containing spaces.

ANSWER:

name="Jahnavi Bohra"

echo '$name'
echo "$name"
echo $name

Single quotes:
Preserve literal text. Variable is not expanded.

Double quotes:
Expand variables and preserve spaces in the value.

Unquoted:
Variable expansion occurs, but word splitting and pathname expansion may occur.

Q1. Create hello.sh to read a name and display a welcome message.

ANSWER:

#!/bin/bash

read -p "Enter your name: " name

echo "Welcome, $name!"

Save as hello.sh.

Run:

chmod +x hello.sh
./hello.sh

Q2. Create sum.sh to perform addition, subtraction, multiplication, division and remainder using two command-line arguments.

ANSWER:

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
    echo "Cannot divide by zero"
else
    echo "Quotient: $((a / b))"
    echo "Remainder: $((a % b))"
fi

Save as sum.sh.

Run:

chmod +x sum.sh
./sum.sh 20 6

Q3. Create grade.sh to assign grades according to marks.

ANSWER:

#!/bin/bash

marks=$1

if ! [[ "$marks" =~ ^[0-9]+$ ]] || [ "$marks" -lt 0 ] || [ "$marks" -gt 100 ]; then
    echo "Invalid marks"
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

Save as grade.sh.

Run:

chmod +x grade.sh
./grade.sh 85

Q4. Create even_odd.sh to check whether a number is even or odd.

ANSWER:

#!/bin/bash

n=$1

if [ $((n % 2)) -eq 0 ]; then
    echo "$n is even"
else
    echo "$n is odd"
fi

Save as even_odd.sh.

Run:

chmod +x even_odd.sh
./even_odd.sh 17

Q5. Create a menu-driven calculator using case.

ANSWER:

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

Save as calculator.sh.

Run:

chmod +x calculator.sh
./calculator.sh

Q6. Create factorial.sh to calculate factorial using a loop.

ANSWER:

#!/bin/bash

n=$1
fact=1

for ((i=1; i<=n; i++))
do
    fact=$((fact * i))
done

echo "Factorial of $n = $fact"

Save as factorial.sh.

Run:

chmod +x factorial.sh
./factorial.sh 5

Output:

Factorial of 5 = 120

Q7. Create table.sh to display multiplication table from 1 to 10.

ANSWER:

#!/bin/bash

n=$1

for ((i=1; i<=10; i++))
do
    echo "$n x $i = $((n * i))"
done

Save as table.sh.

Run:

chmod +x table.sh
./table.sh 7

Q8. Make scripts executable and execute them.

ANSWER:

chmod +x hello.sh
chmod +x sum.sh
chmod +x grade.sh
chmod +x even_odd.sh
chmod +x calculator.sh
chmod +x factorial.sh
chmod +x table.sh

Execute:

./hello.sh
./sum.sh 20 6
./grade.sh 85
./even_odd.sh 17
./calculator.sh
./factorial.sh 5
./table.sh 7


Q1. Create file_check.sh to check file properties.

ANSWER:

#!/bin/bash

path=$1

if [ -e "$path" ]; then
    echo "Exists"
else
    echo "Does not exist"
fi

if [ -f "$path" ]; then
    echo "Regular file"
fi

if [ -d "$path" ]; then
    echo "Directory"
fi

if [ -r "$path" ]; then
    echo "Readable"
fi

if [ -w "$path" ]; then
    echo "Writable"
fi

if [ -x "$path" ]; then
    echo "Executable"
fi

Save as file_check.sh.

Run:

chmod +x file_check.sh
./file_check.sh students.txt

File test operators:

-e  Path exists.
-f  Regular file.
-d  Directory.
-r  Readable.
-w  Writable.
-x  Executable/searchable.

Q2. Create file_count.sh to count regular files recursively.

ANSWER:

#!/bin/bash

dir=$1

if [ ! -d "$dir" ]; then
    echo "Directory does not exist"
    exit 1
fi

count=$(find "$dir" -type f | wc -l)

echo "Number of regular files: $count"

Save as file_count.sh.

Run:

chmod +x file_count.sh
./file_count.sh ~/LinuxLab

Q3. Create backup.sh to create a compressed tar.gz backup in the home directory.

ANSWER:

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
fi

Save as backup.sh.

Run:

chmod +x backup.sh
./backup.sh ~/LinuxLab

Q4. Create search.sh to search recursively for a word and display filenames, line numbers and matching lines.

ANSWER:

#!/bin/bash

word=$1
dir=$2

if [ -z "$word" ] || [ ! -d "$dir" ]; then
    echo "Usage: $0 word directory"
    exit 1
fi

grep -rn -- "$word" "$dir"

Save as search.sh.

Run:

chmod +x search.sh
./search.sh Linux ~/LinuxLab

-r  Recursive search.
-n  Displays line numbers.
-i  Optional case-insensitive search.

Q5. Create sum_numbers.sh to calculate sum from 1 to N using while.

ANSWER:

#!/bin/bash

n=$1
i=1
sum=0

while [ "$i" -le "$n" ]
do
    sum=$((sum + i))
    i=$((i + 1))
done

echo "Sum from 1 to $n = $sum"

Save as sum_numbers.sh.

Run:

chmod +x sum_numbers.sh
./sum_numbers.sh 10

Output:

Sum from 1 to 10 = 55

Q6. Create prime.sh to check whether a number is prime.

ANSWER:

#!/bin/bash

n=$1

if [ "$n" -lt 2 ]; then
    echo "$n is not prime"
    exit
fi

is_prime=1

for ((i=2; i*i<=n; i++))
do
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

Save as prime.sh.

Run:

chmod +x prime.sh
./prime.sh 17

Q7. Read N student names and marks. Calculate total, average, highest and lowest marks.

ANSWER:

#!/bin/bash

read -p "Enter number of students: " n

total=0
highest=-1
lowest=101

for ((i=1; i<=n; i++))
do
    read -p "Enter student name: " name
    read -p "Enter marks: " marks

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

Save as student_marks.sh.

Run:

chmod +x student_marks.sh
./student_marks.sh

Q8. Display date and time with a greeting based on the current hour.

ANSWER:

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

Save as greeting.sh.

Run:

chmod +x greeting.sh
./greeting.sh



NAVIGATION:

pwd
ls
ls -a
ls -l
ls -lah
cd ..
cd ~
mkdir directory
mkdir -p parent/child
rmdir directory

FILE OPERATIONS:

touch file.txt
cat file.txt
nano file.txt
vi file.txt
head -n 5 file.txt
tail -n 3 file.txt
cp source.txt destination.txt
mv old.txt new.txt
rm file.txt
stat file.txt
file file.txt
du -sh directory

SEARCH AND TEXT PROCESSING:

grep "word" file.txt
grep -i "word" file.txt
grep -n "word" file.txt
grep -in "word" file.txt
grep -v "word" file.txt
grep -r "word" directory
cut -d ':' -f 2 file.txt
sort file.txt
sort -n file.txt
uniq file.txt
wc -l file.txt
sed 's/old/new/' file.txt

PERMISSIONS AND ACL:

chmod 644 file.txt
chmod 755 script.sh
chown user:group file.txt
chgrp group file.txt
getfacl file.txt
setfacl -m u:username:rw file.txt
setfacl -x u:username file.txt

ENVIRONMENT:

echo "$SHELL"
echo "$USER"
echo "$HOME"
echo "$PATH"
which bash
hostname
date
env

SHELL SCRIPTING:

chmod +x script.sh
./script.sh
./script.sh arg1 arg2

ARCHIVING:

tar -czf backup.tar.gz directory/
tar -xzf backup.tar.gz

IMPORTANT PRACTICAL REMINDERS:

1. Always check your current directory using pwd.
2. Use mkdir -p for nested directory creation.
3. Use >> to append content without deleting existing data.
4. Use > to overwrite a file.
5. Use chmod +x before executing a shell script.
6. Use ./script.sh to execute a script in the current directory.
7. Use getfacl to verify ACL changes.
8. Use ls -l to verify file permissions.
9. Use find to search recursively for files.
10. Use grep -n to display matching lines with line numbers.
11. Use sort before uniq when duplicate lines may not be adjacent.
12. Use sudo for administrative tasks such as creating users and groups.
