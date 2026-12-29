## What is a Bash Script File?

A Bash script is a text file containing a sequence of Linux commands that Bash executes one after another.
Usually, we save Bash scripts with the `.sh` extension.

For Example:
`hello.sh`

### Real-life example:
Suppose you need to execute these commands every morning:

``` bash
date
whoami
pwd
df -h
free -h

```
Instead of typing all five commands separately every day, you can save them inside one Bash script and execute them together.
That's the purpose of shell scripting: Automation.

---

## How to create your first Bash script

- Create a script file.
``` bash
touch hello.sh
```

- Open the file using Vim.
``` bash
Open the file using Vim.
```

- Now press `i` to enter insert mode and write:
``` bash
#!/bin/bash

echo "Hello, World!"
echo "Welcome to Bash Scripting"
echo "I am learning Linux for DevOps"
```

- Save and exit:
1. Press Esc.
2. Type :wq.
3. Press Enter.


---


## Understanding the Shebang (#!/bin/bash)

This is one of the most important concepts in Bash scripting.

``` bash
#!/bin/bash
```
It is called the Shebang.
A shebang is a special sequence at the beginning of a script that specifies which interpreter should execute that script.

Here:
#!	-> Identifies the interpreter directive
/bin/bash	-> Path of the Bash interpreter


---

## How to execute a Bash script

There are two common ways.
### Method 1: Using the Bash command

Execute:
``` bash
bash hello.sh
```

Output:
```
Hello, World!
Welcome to Bash Scripting
I am learning Linux for DevOps 
```

Here, Bash directly reads and executes the script.

**Notice** that executable permission is not required when you explicitly invoke the interpreter like this.


### Method 2: Using executable permission

- First, give the file execute permission:
``` bash
chmod +x hello.sh
```

- Now execute:
``` bash
./hello.sh
```

Why do we use ./?
- `.` means the current directory.
- `/` separates the directory from the filename.
- `hello.sh` is your script.
So `./hello.sh` means execute `hello.sh` from the current directory.


---


## Why do we need chmod +x?

When you create a file using touch, it generally does not have executable permission.


**Check permissions:**
``` bash
ls -l hello.sh
```

**Before:**
```
-rw-r--r-- 1 user user 100 hello.sh
```

**After:**
``` bash
chmod +x hello.sh
ls -l hello.sh
```

We will se output:
```
-rwxr-xr-x 1 user user 100 hello.sh
```

The x indicates execute permission.

**Important:** `chmod +x` doesn't execute the script. It only gives the file permission to be executed.


---


Important Practical Terms and their use:
vim hello.sh	-> Use to Edit the script
cat hello.sh	-> Use to Display the script contents

---