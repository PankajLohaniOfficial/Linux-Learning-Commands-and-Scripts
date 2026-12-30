## What is a variable?

A variable is a named storage location, which is used to store data that can be accessed and reused throughout a script.
In simple words, a variable allows us to store a value under a name so that we don't have to write that value repeatedly.


- Real-life example
Imagine you're managing a Linux server and your username is developer.
Instead of writing developer repeatedly in your script, you can store it in a variable:

``` bash
username="developer"
```
Now whenever you need the username, you can use:

``` bash
echo "$username"
```

--> Output Will Be <--
```
developer
```

![variable image](../image%20assets/image-2.png)


---

## How to declare a variable in Bash

The syntax is:
``` bash
variable_name="value"
```

**Example:**
``` bash
name="Pankaj"
age=24
city="Haldwani"
```

Here:
- name is the variable name.
- Pankaj is its value.
- age stores the number 24.
- city stores the city name.

---

**Important Bash rule:** Do not put spaces around the = sign.

**Correct Example:**

``` bash
name="Pankaj"
```

**Incorrect Example:**

``` bash
name = "Pankaj"
```

### Why it use to be like this :
Because Bash interprets spaces as command and argument separators. It will try to execute name as a command.

---

## How to access a variable
To access a variable, uwe se the `$` symbol before its name.

Example:
``` bash
name="Pankaj"
echo $name
```

Output
```
Pankaj
```


- You can also use curly braces:
``` bash
echo ${name}
```
Both use to work.


### Why use curly braces?
They help separate a variable name from surrounding text.

**Example:**
``` bash
name="Pankaj"

echo "${name}123"
```

Output
```
Pankaj123
```

**Note : Without braces, $name123 would be treated as a different variable named name123.**

---