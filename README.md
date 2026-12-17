# 🐧 Experiment 12: Shell Scripting with Command-Line Arguments and File Operations

<div align="center">

![Linux](https://img.shields.io/badge/Platform-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

**Linux Administration Laboratory**

*Practical Bash Scripting for User Verification and File Management*

</div>

---

## 📖 Overview

This experiment focuses on using **Bash shell scripting** to automate common Linux operations. It demonstrates how command-line arguments, conditional statements, and standard Linux utilities can be combined to perform user verification, file copying, file searching, counting, and text file management.

Four shell scripts are developed to understand the practical applications of Bash scripting in Linux system administration.

---

## 🎯 Objectives

- Understand the fundamentals of Bash shell scripting.
- Learn how to pass command-line arguments to shell scripts.
- Verify whether a particular user is logged into the system.
- Perform file copying using shell commands.
- Search for files based on their extensions and count them.
- Read, write, and update text files using shell scripts.
- Avoid duplicate entries while maintaining file contents.

---

## 🖥️ Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu Linux |
| Shell | GNU Bash |
| Interface | Linux Terminal |
| Language | Bash Shell Scripting |
| Utilities | `who`, `grep`, `cp`, `ls`, `wc`, `touch`, `echo` |

---

## 📂 Programs Included

### 1. Check User Login

**Filename:** `Check_User_Login.sh`

Checks whether a given user is currently logged into the Linux system.

**Concepts Used:**
- Command-line arguments
- `who` command
- `grep` command
- Conditional statements

### 2. Copy File Using Command-Line Arguments

**Filename:** `Copy_File.sh`

Copies a specified file from a source location to a destination using command-line arguments.

**Concepts Used:**
- Positional parameters
- File handling
- `cp` command
- Argument processing

### 3. Count Files with `.ca` Extension

**Filename:** `Count_CA_Files.sh`

Searches for files having the `.ca` extension and displays their count.

**Concepts Used:**
- File searching
- Pattern matching
- `ls` command
- `wc -l` command

### 4. Add City to File

**Filename:** `Add_City_To_File.sh`

Adds a city name to a text file while checking for existing entries to prevent duplicates.

**Concepts Used:**
- File creation and handling
- Text searching using `grep`
- `touch` command
- `echo` command
- Conditional statements

---

## ⚙️ Linux Commands Used

| Command | Description |
|---|---|
| `who` | Displays users currently logged into the system. |
| `grep` | Searches for matching text or patterns. |
| `cp` | Copies files from one location to another. |
| `ls` | Lists files and directories. |
| `wc -l` | Counts the number of lines. |
| `touch` | Creates an empty file if it does not exist. |
| `echo` | Displays text or writes text into a file. |

---

## 📁 Repository Structure

```text
linux-lab-12-shell-scripting-file-operations/
│
├── README.md
├── Check_User_Login.sh
├── Copy_File.sh
├── Count_CA_Files.sh
└── Add_City_To_File.sh
```

---

## 🚀 Skills Gained

- Bash Shell Scripting
- Command-Line Argument Handling
- Conditional Statements
- Linux File Operations
- User Login Verification
- File Searching and Counting
- Text Processing
- Basic Linux Automation

---

## 📚 Learning Outcomes

After completing this experiment, I gained practical knowledge of:

- Creating and executing Bash shell scripts.
- Passing input values through command-line arguments.
- Checking user login information using Linux commands.
- Copying files through shell scripts.
- Searching for files with a particular extension.
- Counting matching files.
- Updating text files while preventing duplicate entries.
- Using standard Linux utilities to automate administrative tasks.

---

## 🎯 Result

Successfully developed four Bash shell scripts to perform **user login verification, file copying, file searching and counting, and city record management** using command-line arguments and Linux utilities.

---

## 🛠️ Technologies Used

- Ubuntu Linux
- GNU Bash
- Linux Terminal
- Shell Scripting
- Unix/Linux Utilities

---

<div align="center">

## ⭐ Linux Administration Lab – Experiment 12 ⭐

**Learning Linux Automation Through Bash Scripting**

**B.E. Computer Science and Engineering**  
**Mepco Schlenk Engineering College**

</div>
