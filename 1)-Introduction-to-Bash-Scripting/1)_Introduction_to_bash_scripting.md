1)- Introduction to Bash Scripting

---

## What is a Shell?

**- - - - Definition - - - -**
A Shell is a command-line interpreter that acts as an interface between the user and the operating system.

**In simple :** Shell takes commands from the user, interprets them, and requests the operating system to execute them.



**For Example-**
suppose you execute:

`mkdir pankaj`

**What happens?**
1. You enter the command in the terminal.
2. The shell interprets the command.
3. The shell requests the operating system to create the directory.
4. Linux creates the directory.
5. You get control back in the terminal.


![Image of process that takes place](image.png)

- User - > Gives commands
- Terminal - > Provides interface to enter commands
- Shell - > Interprets commands
- Kernel - > Manages hardware and system resources


**Important**: 
The shell does not directly control hardware. The kernel handles core operating-system operations.

---


## Why do we need a Shell?

Imagine we want to perform these operations:
- Create 100 users.
- Create 50 directories.
- Take daily server backups.
- Monitor disk usage.
- Start or stop services.


We can perform these tasks manually, but it takes time.
The shell allows us to execute commands and automate such tasks.
This is why Shell is very important in Linux administration and DevOps.


---

