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


## Types of Environment Variables

![Types of Env Variables](../image%20assets/image-4.png)

Check them practically:
``` bash
echo "$HOME"
echo "$USER"
echo "$SHELL"
echo "$PATH"
echo "$PWD"
echo "$LANG"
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
A string variable is a variable that stores text or a sequence of characters, such as a name, city, message, username, or filename. 

``` bash
name="Pankaj"
city="Haldwani"
message="Welcome to Linux"
```
Here:
- name stores the text Pankaj.
- city stores the text Haldwani.
- message stores the text Welcome to Linux.


### Single quotes vs Double quotes

Double quotes (" ") allow variable expansion.

``` bash
name="Pankaj"
echo "My name is $name"
```

Output:
```
My name is Pankaj
```


Single quotes (' ') prevent variable expansion.
``` bash
name="Pankaj"
echo 'My name is $name'
```


```
Output:
My name is $name
```



### String concatenation
Concatenation means joining two or more strings.
Example:
``` bash
first_name="Pankaj"
last_name="Lohani"

full_name="${first_name} ${last_name}"

echo "$full_name"
```

Output:
```
Pankaj Lohani
```

**Notice ${first_name}. Curly braces clearly identify where the variable name ends.**





### String length
You can find the length of a string using `${#variable}`.
``` bash
name="Pankaj"

echo "${#name}"
```

Output:
```
6
```









---
---








## 6. Numeric/Integer Variables

- What is a Numeric Variable?
A numeric variable is a variable used to store numerical values, such as integers, which can be used in mathematical calculations.

Ex :
``` bash
declare -i age=24
declare -i salary=30000
declare -i count=10
```

`declare -i` tells Bash to treat a variable as an integer variable.




Another Example:
``` bash
#!/bin/bash

declare -i age=24
declare -i marks=85

echo "Age: $age"
echo "Marks: $marks"
```

Output:
```
Age: 24
Marks: 85
```



### Difference between normal variable and integer variable

**Without declare -i:**
``` bash
num=10
num=20+5

echo "$num"
```

Output:
```
20+5
```

**Why?** Because Bash treats it as a normal string.





**With declare -i:**
``` bash
declare -i num=10
num=20+5

echo "$num"
```

Output:
```
25
```

**Why?** Because declare -i tells Bash to evaluate the assigned value as an arithmetic expression.



### Can we perform calculations directly?

Yes!

Example:
``` bash
#!/bin/bash

declare -i a=10
declare -i b=20
declare -i sum

sum=a+b

echo "Sum: $sum"
```

Output:
```
Sum: 30
```

**Notice** that we don't need `$((a+b))` here because the variable sum has been declared with `-i`.

However, `$(( ))` is still commonly used in Bash scripts because it makes arithmetic operations explicit.






---
---








## Array Variable?
An array is a variable that stores multiple values under a single variable name, where each value is accessed using its index.


Example if we not use the array variable:
``` bash
student1="Rahul"
student2="Amit"
student3="Pankaj"
student4="Rohit"
student5="Sumit"
```

but if we will have 100 students then it will be hard or difficult to make 100 diff variables for them.
therefore for solving this problem we use array variable.
array can store multiple values inside it .


``` bash
students=("Rahul" "Amit" "Pankaj" "Rohit" "Sumit")
```
now like the all students are stored on this array variable **students**.





So the Array variable is basically divided into two parts:
- Indexed Array
- Associative Array




### Indexed Array:
