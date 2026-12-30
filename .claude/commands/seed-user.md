---
description: create a single dummy user in the database
allowed-tools: Read, Bash(python:*)
---

Read database/db.py to understand the users table.
Schema and the get_db() helper.

then write and run a python script using Bash that:

1. Create a realistic random Indian user using your own knowledge of Indian names across regions:
 -Name: a realistic indian first+last name
 -Email : dervied from name with a random 2-3 digit number suffix(eg rahulsharma91@gmail.com)
 -Password:"password123" hased with werkseug's
 generate password hash

 -created_at:Current datetime

 2. Checks if the generated email already exits in the user table. if it does, regenerate untill unique.

 3.Inserts the user into the database using the same get_db() pattern found in db.py.

 4. Prints confirmation
 -id
 -name
 -email
