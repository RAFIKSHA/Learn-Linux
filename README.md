# 🚀 Linux Complete Practical Guide

## From Absolute Beginner to Intermediate

---

# Lab 1: Opening the Terminal

First command:

```bash
echo "Hello Linux"
```

Output:

```text
Hello Linux
```

Congratulations 🎉 You executed your first Linux command.

---

# Lab 2: Know Your System

## Who am I?

```bash
whoami
```

Output:

```text
rafik
```

Shows the current logged-in user.

---

## Current Directory

```bash
pwd
```

Output:

```text
/home/rafik
```

Meaning:

```text
Print Working Directory
```

Shows your current location.

---

## Linux Version

```bash
uname -a
```

Shows Linux kernel information.

---

# Lab 3: Exploring Files and Folders

## List Files

```bash
ls
```

---

## Detailed List

```bash
ls -l
```

---

## Show Hidden Files

```bash
ls -la
```

Files beginning with `.` are hidden.

Example:

```text
.bashrc
.profile
```

---

# Lab 4: Create Your First Project

Create a training folder:

```bash
mkdir Linux_Practice
```

Check:

```bash
ls
```

Output:

```text
Linux_Practice
```

---

## Enter Folder

```bash
cd Linux_Practice
```

Check location:

```bash
pwd
```

Output:

```text
/home/user/Linux_Practice
```

---

# Lab 5: Working with Files

## Create File

```bash
touch notes.txt
```

Check:

```bash
ls
```

Output:

```text
notes.txt
```

---

## Create Multiple Files

```bash
touch file1.txt file2.txt file3.txt
```

Check:

```bash
ls
```

---

# Lab 6: Write Data into Files

## Create Content

```bash
echo "Linux Commands" > notes.txt
```

---

## View Content

```bash
cat notes.txt
```

Output:

```text
Linux Commands
```

---

## Add More Content

```bash
echo "File Management" >> notes.txt
```

View again:

```bash
cat notes.txt
```

Output:

```text
Linux Commands
File Management
```

---

# Lab 7: Copy and Move Files

## Copy File

```bash
cp notes.txt backup.txt
```

Check:

```bash
ls
```

Output:

```text
backup.txt
notes.txt
```

---

## Rename File

```bash
mv backup.txt old_notes.txt
```

Check:

```bash
ls
```

---

## Move File

Create folder:

```bash
mkdir documents
```

Move file:

```bash
mv old_notes.txt documents/
```

---

# Lab 8: Delete Files

Delete file:

```bash
rm file1.txt
```

---

Delete multiple files:

```bash
rm file2.txt file3.txt
```

---

Delete folder:

```bash
rmdir documents
```

Folder must be empty.

---

# Lab 9: Reading Large Files

Create file:

```bash
cat > students.txt
```

Type:

```text
Rahul
Priya
Amit
Rohit
```

Press:

```text
CTRL + D
```

to save.

---

View:

```bash
cat students.txt
```

---

First lines:

```bash
head students.txt
```

---

Last lines:

```bash
tail students.txt
```

---

# Lab 10: Searching

Search text:

```bash
grep "Rahul" students.txt
```

Output:

```text
Rahul
```

---

Ignore case:

```bash
grep -i "rahul" students.txt
```

---

# Lab 11: Find Files

Find file:

```bash
find . -name notes.txt
```

Output:

```text
./notes.txt
```

---

Find all text files:

```bash
find . -name "*.txt"
```

---

# Lab 12: File Permissions

Check permissions:

```bash
ls -l
```

Output:

```text
-rw-r--r--
```

---

Meaning:

```text
r = Read
w = Write
x = Execute
```

---

Give execute permission:

```bash
chmod +x notes.txt
```

Check:

```bash
ls -l
```

---

# Lab 13: Users and Groups

Current user:

```bash
whoami
```

---

Logged-in users:

```bash
who
```

---

User ID:

```bash
id
```

---

# Lab 14: Process Management

Show running processes:

```bash
ps
```

---

Detailed processes:

```bash
ps aux
```

---

Real-time monitoring:

```bash
top
```

Exit:

```text
q
```

---

# Lab 15: Networking

Check IP:

```bash
ip addr
```

---

Internet test:

```bash
ping google.com
```

Stop:

```text
CTRL + C
```

---

Host IP:

```bash
hostname -I
```

---

# Lab 16: Disk Usage

Storage information:

```bash
df -h
```

---

Folder size:

```bash
du -sh .
```

---

# Lab 17: Package Management (Ubuntu)

Update repositories:

```bash
sudo apt update
```

---

Upgrade packages:

```bash
sudo apt upgrade
```

---

Install Git:

```bash
sudo apt install git
```

---

Check Git:

```bash
git --version
```

---

# Lab 18: Compression

Create zip:

```bash
zip project.zip *.txt
```

---

Extract:

```bash
unzip project.zip
```

---

Create tar archive:

```bash
tar -cvf backup.tar *.txt
```

---

Extract:

```bash
tar -xvf backup.tar
```

---

# Lab 19: Pipes

Linux's most powerful feature.

Example:

```bash
ls | grep txt
```

Meaning:

```text
Output of ls
becomes input of grep
```

---

Count files:

```bash
ls | wc -l
```

Output:

```text
5
```

---

# Lab 20: Complete Mini Project

Create project:

```bash
mkdir Student_Project
cd Student_Project
```

Create files:

```bash
touch students.txt marks.txt
```

Add data:

```bash
echo "Rahul" > students.txt
echo "Priya" >> students.txt
echo "Amit" >> students.txt
```

View:

```bash
cat students.txt
```

Search:

```bash
grep "Rahul" students.txt
```

Copy:

```bash
cp students.txt backup.txt
```

Check permissions:

```bash
ls -l
```

Compress:

```bash
zip project.zip *.txt
```

Check files:

```bash
ls
```

---

# Most Important Commands for Interviews

```bash
pwd
ls
cd
mkdir
touch
cat
cp
mv
rm
grep
find
chmod
ps
top
kill
ping
ip addr
df
du
zip
tar
```

# Learning Roadmap

```text
Linux Basics
      ↓
Files & Directories
      ↓
Permissions
      ↓
Processes
      ↓
Networking
      ↓
Package Management
      ↓
Shell Scripting
      ↓
Git & Linux
      ↓
Docker
      ↓
Cloud & DevOps
```

This practical sequence is ideal for a **2–3 hour Linux masterclass** where students execute every command and learn Linux through hands-on practice.
