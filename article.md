# 🧩 Automating Linux User Management with a Bash Script

### 🚀 Overview
In a DevOps environment, system administrators often need to create multiple users and assign them to specific groups. Manually doing this can be slow and error-prone.  
This article explains a Bash script (`create_users.sh`) that automates this task securely and efficiently.

---

### 🧠 Objective
Write a script that:
- Reads usernames and group names from a text file (`user;groups`)
- Creates users and personal groups
- Assigns them to secondary groups
- Generates random passwords
- Logs all actions
- Stores passwords securely in `/var/secure/user_passwords.csv`

---

### 🧩 Input Format
Each line of the input file follows this format:

