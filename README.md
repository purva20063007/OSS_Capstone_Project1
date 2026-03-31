# Open Source Software Audit – Git

## Student Details

* Name:Purva Popli
* Registration Number: 24BCE10379

---

## Chosen Software

Git (Distributed Version Control System)

---

## Project Overview

This project presents a detailed audit of Git, one of the most widely used open-source version control systems. It explores Git’s origin, licensing, philosophy, and its role in modern software development.

The project also demonstrates practical Linux skills through shell scripting, highlighting how open-source tools are used and automated in real environments.

---

## About Git

Git is a distributed version control system created by Linus Torvalds in 2005. It was designed to handle large projects efficiently while maintaining speed, data integrity, and flexibility.

Git enables developers to track changes, collaborate across teams, and manage code history effectively. It forms the backbone of platforms like GitHub and GitLab.

---

## Shell Scripts Included

### Script 1: System Identity Report

Displays:

* Kernel version
* Logged-in user
* System uptime
* OS distribution details
* Date and time

---

### Script 2: FOSS Package Inspector

* Checks if Git is installed
* Displays version, license, and summary
* Uses conditional logic and case statements

---

### Script 3: Disk and Permission Auditor

* Audits system directories like /etc, /var/log, /home
* Displays permissions and disk usage
* Includes check for Git-related directories

---

### Script 4: Log File Analyzer

* Reads system log files
* Counts occurrences of keywords like "error"
* Demonstrates file processing and loops

---

### Script 5: Open Source Manifesto Generator

* Takes user input
* Generates a personalized open-source philosophy statement
* Saves output to a text file

---

## How to Run the Scripts

### Prerequisites

* Linux environment (Ubuntu / WSL recommended)
* Git installed
* Bash shell

### Steps

1. Clone the repository:

```
git clone https://github.com/your-username/oss-audit-[rollnumber].git
```

2. Navigate into the folder:

```
cd oss-audit-[rollnumber]
```

3. Give execution permissions:

```
chmod +x *.sh
```

4. Run the scripts:

```
./script1.sh
./script2.sh
./script3.sh
./script4.sh /var/log/syslog
./script5.sh
```

---

## Key Concepts Used

* Bash scripting
* Variables and command substitution
* Conditional statements (if-else, case)
* Loops (for, while)
* File handling and text processing
* Linux system commands

---

## Conclusion

This project demonstrates how Git, as an open-source tool, has revolutionized software development. It also highlights the importance of Linux and shell scripting in interacting with and understanding open-source systems.

---

## License

This project is created for academic purposes as part of the Open Source Software course.
