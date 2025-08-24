# Email Application in Java
A simple Java console-based application that simulates the creation of employee email accounts for a fictional company. This project demonstrates core object-oriented programming concepts, user interaction via the console, and basic password generation logic.

# Features
- Create a company email address based on user input
- Assign department codes interactively
- Generate secure random passwords
- Set and retrieve mailbox capacity
- Set and retrieve alternate email addresses
- Change account password
- Display user account information

   # Technologies Used
- Java (JDK 8+)
- Scanner class for user input
- Object-Oriented Programming (OOP)

   # Project Structure
emailapp/
├── Email.java       // Core class with all email logic
└── Main.java        // (Optional) Driver class to test functionality


  # How It Works
- The user provides their first and last name.
- They're prompted to choose a department using a numeric code:
- 1 for Sales
- 2 for Development
- 3 for Accounting
- 0 for None
- A random password is generated using a mix of letters, numbers, and symbols.
- An email address is constructed using the format:
firstname.lastname@department.anycompany.com

