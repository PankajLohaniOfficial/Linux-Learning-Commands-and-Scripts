
---
## What is a Shell?
---

**Definition :-**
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


![Image of process that takes place](../image%20assets/image.png)

- User - > Gives commands
- Terminal - > Provides interface to enter commands
- Shell - > Interprets commands
- Kernel - > Manages hardware and system resources


**Important**: 
The shell does not directly control hardware. The kernel handles core operating-system operations.

---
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


## What is Bash?
Bash stands for **Bourne Again Shell**.
It is  a popular Unix shell that allows users to execute commands and write scripts to automate tasks.

![Example of bash](../image%20assets/image-1.png)


---

## What is Shell Scripting?
Shell scripting is the process of writing multiple shell commands in a file so that they can be executed together to automate tasks.
Instead of manually executing 10 commands every day, you can put them into one script and execute that script.


### Real-world DevOps example
Suppose you manage a Linux server and every day you need to:
1. Check disk space.
2. Check RAM usage.
3. Check running processes.
4. Check service status.
5. Save the output in a log file.
You can automate these tasks using one Bash script.


### Diff bw the Terminal, Shell and Bash:

- Terminal: The application through which you interact with the shell.
- Shell: The program that interprets your commands.
- Bash: One particular shell program.

Think of it like this:
- Terminal = Your mobile phone screen.
- Shell = The person receiving your instructions.
- Bash = The particular person handling those instructions.



---
---

1)- `bash --version` - It use to Check the Bash version.

2)- `echo $SHELL` - Output will be -> `/bin/bash` -> This tells us that our default login shell is Bash.

3)- `ps -p $$` - This Check our's current running shell process.

---