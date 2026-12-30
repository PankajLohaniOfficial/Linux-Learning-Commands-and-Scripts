**Note: Bash does not have strict data types like Python, Java or C. Bash variables are essentially strings, but Bash can interpret their values as numbers when performing arithmetic.**


There are two ways to classify Bash variables:
1. Based on their purpose and scope.
2. Based on the kind of data or value they hold.


# 1. Variables based on purpose and scope:

## 1. Local Variables:
Definition: A local variable is a variable available within the current shell session or script, and it is not automatically passed to child processes.

Example:
``` bash
#!/bin/bash

username="Pankaj"
city="Haldwani"

echo "$username"
echo "$city"
```


Output:
```
Pankaj
Haldwani
```



These variables are available in the current shell environment where they are declared.
Outside they are not available.


- **Real-life example:** Suppose you create a script to calculate an employee's salary. The salary variable is only needed inside that script. You don't need to share it with other programs.


---
---

## 2. Environment Variables
Definition: An environment variable is a variable that stores information and makes it available to child processes and applications.


**Convert a normal variable into an environment variable**
we have to put `export` before the variable name
``` bash
export name
```

### How does an environment variable work internally
![environment variable working](../image%20assets/image-3.png)


## How to create Environment Variables?
There are two common methods.

**Method 1: Declare and export separately**
``` bash 
username="Pankaj"
export username
```

**Method 2: Declare and export in one command**
``` bash
export city="Haldwani"
```

Both methods are valid....





Example of the Environment Variable:
``` bash
#!/bin/bash
username="Pankaj"
export username

bash -c 'echo "$username"'
```

Output:
```
Pankaj
```

Here in the Example:
- username="Pankaj" creates a variable.
- export username makes it available to child processes.
- bash -c starts another Bash process.
- The child process can access the exported variable.




**Real-life DevOps example:**

You might configure an application using:
```bash
export DB_HOST="localhost"
export DB_PORT="3306"
```

**In this caseYour application can read these environment variables to know where its database is running.**





## Important commands to manage Environment Variables

1. `printenv` : Displays environment variables.
This will display the environment variables present on the system.


2. `env` 

3. `export` : Makes shell variables available to child processes.
``` bash
export APP_ENV="production"
```

4. `unset` : Removes a variable from the current shell environment.
``` bash
unset APP_ENV
```

5. `export -p` : Displays the variables currently marked for export.
we can see the exported variables and their declarations from this.
``` bash
export -p
```


---
---


## 3. Global Variables

A global variable is a variable accessible throughout the current shell script, including inside functions, unless its scope is restricted.

``` bash
#!/bin/bash
username="Pankaj" #Here since username is declare outside function it is Global variable
show_user() {
    echo "$username"
}

show_user
```

Output:
```
Pankaj
```

Here, `username` is declared outside the function, so the function can access it.

**Important:** In Bash, variables are global within the shell by default unless declared using local inside a function.





### Can a function modify a global variable?
Yes! Bash functions can modify global variables.
Example:
``` bash
#!/bin/bash

username="Pankaj"

change_name() {
    username="Rahul"
}

echo "Before: $username"

change_name

echo "After: $username"
```

Output:
``` Plain text
Before: Pankaj
After: Rahul
```


- Why did this happen?
Because username is a global variable.
Therefore whn we did inside the function:
``` bash
username="Rahul"
```

the existing global variable value get updated.
therefore the value changes to Rahul



### Real world example of Global Variable:
Suppose you're creating a server monitoring script.

You have multiple functions:
- check_cpu
- check_memory
- check_disk
And you want all functions to access the same server name.

You can use a global variable:

``` bash
#!/bin/bash

SERVER_NAME="production-server"

check_cpu() {
    echo "Checking CPU on $SERVER_NAME"
}

check_memory() {
    echo "Checking memory on $SERVER_NAME"
}

check_disk() {
    echo "Checking disk on $SERVER_NAME"
}

check_cpu
check_memory
check_disk
```


Output:
``` Plain text
Checking CPU on production-server
Checking memory on production-server
Checking disk on production-server
```

---
---

## 4. Local Variables inside Functions

You can also declare variables specifically for a function using the `local` keyword.

Example:
``` bash
#!/bin/bash
show_user() {
    local username="Pankaj"
    echo "$username"
}

show_user

echo "$username"

```

Output:
```
Pankaj
```

- The second echo prints nothing because username is local to the function.


**Remember:**

- local restricts a variable to a function.
- Without local, a variable assigned inside a function is generally available throughout the current shell.


---
---

# 2. Variables based on data or value
These are common ways of describing what a variable stores. They are not strict Bash data types.

## 5. String Variables
Used to store text.

``` bash
name="Pankaj"
city="Haldwani"
role="DevOps Engineer"
```


Access them:
``` bash
echo "$name"
echo "$city"
```


---
---

## 6. Numeric/Integer Variables
