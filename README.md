# 🚀 Linux Practical Guide (Basic to Intermediate)

## Hands-On Commands for Students

---

# Lab 1: Open Terminal & First Command

```bash
echo "Hello Linux"
```

Output:

```text
Hello Linux
```

---

# Lab 2: System Information

## Current User

```bash
whoami
```

---

## Current Location

```bash
pwd
```

Example:

```text
/home/student
```

---

## Linux Version

```bash
uname -a
```

---

# Lab 3: List Files & Folders

## List Files

```bash
ls
```

---

## Detailed View

```bash
ls -l
```

---

## Show Hidden Files

```bash
ls -la
```

---

# Lab 4: Create Directories

## Single Directory

```bash
mkdir Linux_Practice
```

---

## Multiple Directories

```bash
mkdir Python SQL Linux
```

Output:

```text
Python/
SQL/
Linux/
```

---

## Enter Directory

```bash
cd Linux_Practice
```

---

## Go Back

```bash
cd ..
```

---

## Home Directory

```bash
cd ~
```

---

# Lab 5: Create Files

## Single File

```bash
touch notes.txt
```

---

## Multiple Files

```bash
touch file1.txt file2.txt file3.txt
```

Output:

```text
file1.txt
file2.txt
file3.txt
```

---

## Multiple Python Files

```bash
touch main.py app.py test.py
```

Output:

```text
main.py
app.py
test.py
```

---

## Multiple Different Files

```bash
touch data.csv report.txt script.py
```

---

# Lab 6: Write Data to File

## Single Line

```bash
echo "Linux Commands" > notes.txt
```

---

## Append Data

```bash
echo "File Management" >> notes.txt
```

---

## View File

```bash
cat notes.txt
```

Output:

```text
Linux Commands
File Management
```

---

# Lab 7: Create Python File Using cat

This is one of the most practical methods.

## Create Python File

```bash
cat > hello.py
```

Now type:

```python
print("Hello Python")
print("Linux Practical")
```

Save:

```text
CTRL + D
```

---

## Check File

```bash
cat hello.py
```

Output:

```python
print("Hello Python")
print("Linux Practical")
```

---

## Run Python File

```bash
python3 hello.py
```

Output:

```text
Hello Python
Linux Practical
```

---

# Lab 8: Create Multiple Python Files

```bash
touch student.py teacher.py marks.py
```

Check:

```bash
ls
```

Output:

```text
student.py
teacher.py
marks.py
```

---

# Lab 9: Copy Files

```bash
cp notes.txt backup.txt
```

---

## Copy Multiple Files

```bash
cp file1.txt file2.txt Linux/
```

---

# Lab 10: Rename Files

```bash
mv notes.txt linux_notes.txt
```

---

# Lab 11: Move Files

```bash
mv linux_notes.txt Python/
```

---

# Lab 12: Delete Files

```bash
rm backup.txt
```

---

## Delete Multiple Files

```bash
rm file1.txt file2.txt
```

---

# Lab 13: Delete Directory

Empty directory:

```bash
rmdir SQL
```

---

Directory with files:

```bash
rm -r Python
```

---

# Lab 14: Search Inside Files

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

Save:

```text
CTRL + D
```

---

Search:

```bash
grep "Rahul" students.txt
```

Output:

```text
Rahul
```

---

Ignore Case:

```bash
grep -i "rahul" students.txt
```

---

# Lab 15: Find Files

Find specific file:

```bash
find . -name hello.py
```

---

Find all Python files:

```bash
find . -name "*.py"
```

---

Find all text files:

```bash
find . -name "*.txt"
```

---

# Lab 16: File Permissions

Check permissions:

```bash
ls -l
```

Example:

```text
-rw-r--r--
```

Meaning:

```text
r = Read
w = Write
x = Execute
```

---

Give execute permission:

```bash
chmod +x hello.py
```

---

Remove write permission:

```bash
chmod -w hello.py
```

---

# Lab 17: Process Management

Show processes:

```bash
ps
```

---

Detailed processes:

```bash
ps aux
```

---

Live monitoring:

```bash
top
```

Exit:

```text
q
```

---

# Lab 18: Networking

Check IP Address:

```bash
ip addr
```

---

Check Internet:

```bash
ping google.com
```

Stop:

```text
CTRL + C
```

---

Show System IP:

```bash
hostname -I
```

---

# Lab 19: Storage Information

Disk Usage:

```bash
df -h
```

---

Folder Size:

```bash
du -sh .
```

---

# Lab 20: Package Management

Update Packages:

```bash
sudo apt update
```

---

Upgrade Packages:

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

# Lab 21: Compression

Create ZIP:

```bash
zip project.zip *.txt
```

---

Extract ZIP:

```bash
unzip project.zip
```

---

Create TAR:

```bash
tar -cvf backup.tar *.txt
```

---

Extract TAR:

```bash
tar -xvf backup.tar
```

---

# Lab 22: Pipes

List Python Files:

```bash
ls | grep py
```

---

Count Files:

```bash
ls | wc -l
```

---

# Mini Project

## Create Project

```bash
mkdir Student_Project

cd Student_Project
```

---

## Create Multiple Files

```bash
touch students.txt marks.txt report.txt
```

---

## Create Python Program

```bash
cat > calculator.py
```

Type:

```python
a = int(input("Enter First Number: "))
b = int(input("Enter Second Number: "))

print("Addition =", a+b)
print("Subtraction =", a-b)
print("Multiplication =", a*b)
print("Division =", a/b)
```

Save:

```text
CTRL + D
```

---

Run:

```bash
python3 calculator.py
```

---

## Check Files

```bash
ls
```

Output:

```text
calculator.py
students.txt
marks.txt
report.txt
```

---

# Most Important Commands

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
ping
ip addr
df
du
zip
tar
python3
```

# Linux Learning Roadmap

```text
Linux Basics
      ↓
Files & Directories
      ↓
File Permissions
      ↓
Processes
      ↓
Networking
      ↓
Package Management
      ↓
Python on Linux
      ↓
Shell Scripting
      ↓
Git
      ↓
Docker
      ↓
AWS & DevOps
```

This flow is ideal for a **2–3 hour classroom session**, covering file management, Python file creation, multiple file handling, permissions, networking, and essential Linux commands used in real-world development environments.
