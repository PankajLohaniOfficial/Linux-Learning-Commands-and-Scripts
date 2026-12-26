## What is a User in Linux:
- A user in Linux is an identity associated with a person, application, or process that interacts with the operating system.
(Linux में user एक identity होती है जो किसी person, application या process को represent करती है।)
- Linux uses user identities to manage authentication, ownership, permissions, resource access, and system security.


### Real-life example
Imagine we are managing a company.

There are three employees:
- Pankaj — Developer
- Rahul — Tester
- Amit — System Administrator
Now imagine all three employees use the same office computer system.

Would we give everyone access to everything?

Obviously not!
- Pankaj should access development files.
- Rahul should access testing files.
- Amit should have administrative access to manage the system.

Linux works on a similar principle.

Linux creates separate identities for these users and controls what each identity can access.


---

1)- `whoami` - It displays the username of the user currently running your shell.

2)- `id` - This displays your user identity details, including:
- UID — User ID
- GID — Primary Group ID
- Supplementary groups

3)- `w` - This provides information about logged-in users and what they're doing.

4)- `who` - This displays currently logged-in sessions.

---

## Why does linux basicallly need Users:

Linux में users इसलिए बनाए जाते हैं ताकि हर person या application को एक अलग identity दी जा सके।

like अगर system में 10 people काम कर रहे हैं, तो ज़रूरी नहीं है कि सभी को हर file, folder और system setting का access दे|


Linux users की help से यह decide करता है:
- कौन file को read कर सकता है?
- कौन file modify कर सकता है?
- कौन file को execute कर सकता है?
- कौन system की settings change कर सकता है?
- कौन administrative commands execute कर सकता है?



**Five major reasons**
1. Security
Prevent unauthorized users from accessing sensitive files and resources.
Example: A developer cannot access confidential payroll files.


2. Access Control
Decide which users can read, write or execute particular files.
Example: Only the administrator can modify system configuration.


3. Multi-user Environment
Allow multiple users to use the same Linux system with separate identities.
Example: Multiple developers working on a shared Linux server.


4. File Ownership
Associate files and directories with specific users and groups.
Example: Application files owned by an application-specific account.


5. Accountability
Track which user performed particular actions through logs and auditing mechanisms.
Example: Identifying which account executed an administrative command.


---

**IMPORTANT QUES**

Why shouldn't every application run as root?

Answer: Running applications as root gives them extensive privileges. If an application is compromised, an attacker may gain significant control over the system. Dedicated accounts help follow the principle of least privilege.

---

## Creating the user:
**(Creating the user using the method adduser)**

`sudo adduser developer` - This command creates the user whose name is developer.

---

## Switching the user:
`su - developer` - This command basically swithches the user to the developer user which we created earlier.


[Next Topic]("https://github.com/PankajLohaniOfficial/Linux-Learning-Commands-and-Scripts/blob/main/2)-User-Management-%26-File-Permissions/a)-Fundamentals-of-Linux-Users/2)-User-Account-In-Linux.md")