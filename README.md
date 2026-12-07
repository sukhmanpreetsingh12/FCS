# Fundamentals of Computer Science (26CSE0107) — Practical File

This repository contains the complete collection of 13 laboratory experiments for **Fundamentals of Computer Science (26CSE0107)**, organized in serial order as individual PDF reports.

## Student & Course Details

| Field | Details |
| :--- | :--- |
| **Student Name** | Sukhmanpreet Singh |
| **Roll Number** | `2610990914` |
| **Program** | B.E. in Computer Science & Engineering |
| **Semester & Batch** | 1st Semester, 2026 Batch (Session: 2026–2027) |
| **Group** | G-2 |
| **Course Name & Code** | Fundamentals of Computer Science (`26CSE0107`) |
| **Submitted To** | Dr. Tajinder Kaur, Assistant Professor, Department of CSE |
| **Institution** | Chitkara University Institute of Engineering and Technology, Chitkara University, Punjab |

---

## Experiments Index

| Exp. No. | Practical Name | Lab Session | Mapped CO | Key Tools & Concepts | Report PDF |
| :---: | :--- | :---: | :---: | :--- | :--- |
| 01 | Ubuntu Linux Setup, GCC Compilation, File Timestamps & Makefile Automation | Lab 1–2 | CO4 | Ubuntu 22.04 LTS, GCC, GNU Make, `stat`, `touch` | [2610990914_Experiment 01.pdf](./2610990914_Experiment%2001.pdf) |
| 02 | Basic Linux OS Commands: Navigation, File Manipulation, Viewing & Lookup | Lab 3–4 | CO4 | `ls`, `cd`, `cp`, `mv`, `rm`, `cat`, `less`, `whereis`, `whatis` | [2610990914_Experiment 02.pdf](./2610990914_Experiment%2002.pdf) |
| 03 | Directory-Oriented Commands and Nested Directory Workflows | Lab 5–6 | CO4 | `pwd`, `cd`, `mkdir -pv`, `rmdir -pv` | [2610990914_Experiment 03.pdf](./2610990914_Experiment%2003.pdf) |
| 04 | Basic, User Status, and System Utility Commands in Linux | Lab 7–8 | CO4 | `su`, `sudo`, `man`, `help`, `history`, `who`, `whoami`, `id`, `uname`, `uptime`, `free`, `tty`, `cal`, `date` | [2610990914_Experiment 04.pdf](./2610990914_Experiment%2004.pdf) |
| 05 | Process Creation and Management in Linux (fork, exec, wait) | Lab 9–10 | CO4 | POSIX C (`fork()`, `execlp()`, `waitpid()`, `wait()`), GCC | [2610990914_Experiment 05.pdf](./2610990914_Experiment%2005.pdf) |
| 06 | Linux Memory Management and Dynamic Allocation (free, vmstat, malloc, sbrk) | Lab 11–13 | CO2, CO4 | `free`, `vmstat`, `/proc/self/status`, C (`malloc()`, `free()`, `sbrk()`) | [2610990914_Experiment 06.pdf](./2610990914_Experiment%2006.pdf) |
| 07 | Fundamentals of Version Control with Git (Local Repository Workflow) | Lab 14–16 | CO5 | `git config`, `git init`, `git status`, `git add`, `git commit`, `git diff`, `git log` | [2610990914_Experiment 07.pdf](./2610990914_Experiment%2007.pdf) |
| 08 | Integrated Linux CLI Operations: Navigation, File Management, Viewing & Help | Lab 17–19 | CO4 | `pwd`, `cd`, `ls -R`, `mkdir`, `touch`, `cp`, `mv`, `cat`, `head`, `tail`, `less`, `man -k`, `whatis`, `rm -i`, `rmdir` | [2610990914_Experiment 08.pdf](./2610990914_Experiment%2008.pdf) |
| 09 | GitHub Repository Management & Remote Synchronization | Lab 20–21 | CO5 | GitHub, `git branch -M`, `git remote`, `git push`, `git clone`, `git fetch`, `git pull` | [2610990914_Experiment 09.pdf](./2610990914_Experiment%2009.pdf) |
| 10 | Cloud Computing Service Models (IaaS, PaaS, SaaS) & Deployment Models | Lab 22–23 | CO5 | AWS EC2, Render, GitHub Codespaces, Google Workspace, Cloud VM SSH | [2610990914_Experiment 10.pdf](./2610990914_Experiment%2010.pdf) |
| 11 | Cloud-Based Virtual Machine Setup (AWS EC2) & Remote Linux Operations | Lab 24–25 | CO4, CO5 | AWS EC2 (`t2.micro`, Ubuntu 22.04 AMI), Security Groups, Browser SSH | [2610990914_Experiment 11.pdf](./2610990914_Experiment%2011.pdf) |
| 12 | Virtualization Concepts and Local Virtual Machine Deployment (VirtualBox) | Lab 26–28 | CO5 | Oracle VM VirtualBox 7.0, Type-1 vs. Type-2 Hypervisors, Ubuntu Desktop ISO | [2610990914_Experiment 12.pdf](./2610990914_Experiment%2012.pdf) |
| 13 | Computer System Performance Monitoring & Analysis (top, htop, vmstat, iostat, free) | Lab 29–30 | CO2, CO4 | `top`, `htop`, `vmstat`, `iostat` (`sysstat`), `free` | [2610990914_Experiment 13.pdf](./2610990914_Experiment%2013.pdf) |

---

## Tools & Environment Used

* **Operating System:** Ubuntu 22.04 LTS (64-bit) — Local VM & Cloud Instance
* **Compiler & Build Automation:** GCC 11.4.0, GNU Make 4.3, POSIX C Libraries (`<unistd.h>`, `<sys/wait.h>`)
* **Version Control & Collaboration:** Git 2.34+, GitHub (HTTPS/SSH)
* **Cloud & Virtualization:** AWS EC2 (Free Tier `t2.micro`, Asia Pacific Mumbai `ap-south-1`), Oracle VM VirtualBox 7.0
* **System & Performance Monitoring:** `top`, `htop`, `vmstat`, `iostat` (`sysstat`), `free`, `/proc` filesystem

## Course Outcomes Covered

* **CO2:** Analyze computer memory hierarchy, dynamic allocation, and hardware subsystem performance telemetry.
* **CO4:** Execute Linux command-line workflows, C compilation/build automation, POSIX process management, and system diagnostics.
* **CO5:** Apply Git/GitHub version control workflows, hypervisor virtualization, and cloud computing service/deployment models.

## Repository Structure

```text
.
├── README.md
├── 2610990914_Experiment 01.pdf
├── 2610990914_Experiment 02.pdf
├── 2610990914_Experiment 03.pdf
├── 2610990914_Experiment 04.pdf
├── 2610990914_Experiment 05.pdf
├── 2610990914_Experiment 06.pdf
├── 2610990914_Experiment 07.pdf
├── 2610990914_Experiment 08.pdf
├── 2610990914_Experiment 09.pdf
├── 2610990914_Experiment 10.pdf
├── 2610990914_Experiment 11.pdf
├── 2610990914_Experiment 12.pdf
└── 2610990914_Experiment 13.pdf
```

> **Note:** Two-digit zero-padded numbering (`01`–`13`) is used so GitHub and file managers display all experiments in strict serial order.
