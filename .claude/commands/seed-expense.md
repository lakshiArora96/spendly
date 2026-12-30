---
description: Seed realistic dummy expenses for a specifi user

argument-hit:"<user_id> <count> <months>"
allowed-tools: Read,Bash(python:*)

---
Read database/db.py to understand the expense table schmea, the db connection pattern, and the database file name.

User input: $ARGUMENTS

## step 1 - Parse arguments

Extract from $ARGUMENTS
- user_id - Integer
- count - integer, number of expense to create
- months integer, how many past months to spread them across

if any argument is missing or not a valid integer, stop and say:
"Usage: /seed-expenses <user_id> <count> <months>
Example: /seed-expenses 1 50 6"


## Step 2 - Verify user exists

Before generating anything, confirm the user_id exists
in the users table. if not, stop and say:"No user found with id <user_id>."


## Step 3- Generate and insert expenses

Write and run a Pyhton script that:

1. spread expenses randomly across the past <months> months

2. Uses these categories with realistic indian descriptions and amounts:
-Food: 50-800
-Transport:30-500
-Bills:200-3000
-Health: 100-2000
-Entertainment:100-1500
-shopping :400-3000
-Other :50-1000

3. Distributes categories roughly propportionally
(Food most common, Health and Enteryainment least)

4. Used the db connection pattern from db.py

- do not hardcode datbase file name

5. Use parametrized queries only  -no string formatting in sql

6. Insert all the expenses in single transaction

- roll back everything if any insert facils

## steo 4 - confirm

print:
- how many expenses are inserted
- the date range they span
- Sample of five inserted records



