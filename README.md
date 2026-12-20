# Snudge
Snudge is a simple ticketing system for those people in your life who are just not good with technology. Snudge is a place for these people to create simple request tickets for experts to help them solve their problems. Users can also withdraw any pending tickets, view their pending and completed tickets, and change their account information

## Features
•	Signing up/logging in
•	Changing user information (First name, Last name, Username, Password, Email, & Phone number)
•	Creating tickets
•	Viewing all/single pending and completed tickets
•	Withdrawing/Reopening tickets
•	Marking tickets as complete (Admin)
•	Viewing all/single user tickets (Admin)

## Why I Built This
My grandma will often call me when she is struggling to figure out how to complete tasks on her phone or laptop. When given the creative freedom to develop a project in my Advanced Programming class, applying advanced techniques learned throughout the course, the idea to create something to help me assist her came to life.

## Advanced Programming Techniques Used
- UI, controls, and events using Avalonia
- MySQL database operations
- Password Encryption using PBKDF2 with HMACSHA256

## Technologies Used
- JetBrains Rider
- Avalonia
- MySQL Workbench

## Planned Features
- Expanded Admin privileges
    - Managing user accounts
    - Reopening withdrawn tickets
    - Deleting ticket records
- Adding FAQs
- Improving validation rules
- Using MVVM for dynamic content generation
- Locking accounts for multiple failed sign in attempts

## Required Software
- JetBrains Rider 2026.2.3.1
- Avalonia
- MySQL Workbench 26.10.0.0
- MySQL 8.0 (Set up root password as 1234)


## Setup Steps
1. Create a new connection on MySQL Workbench with:
   User Name: root
   Password: 1234
   All other settings should be default
2. Open and execute the SnudgeTables.sql file within the connection (This will create the Snudge DB tables and the Admin Account)
3. Keep MySQL Workbench open
4. Open the Snudge.sln solution file with JetBrains Rider
5. Build the solution (Ctrl + B)
6. Run Snudge (Ctrl + F5)
7. Make sure to sign up!

Admin Account Credentials:
Username: AdminAcct
Password: ForCIS314!

## Future Plans
I would like to make Snudge run on a single, public database, so my grandma and I can actually use this to communicate with each other.

## Screenshots
