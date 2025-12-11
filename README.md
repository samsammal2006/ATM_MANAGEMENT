🏧 ATM Management System – Java + MySQL

A simple console-based ATM Management System built using Java, JDBC, and MySQL.
This project demonstrates CRUD operations, JDBC connectivity, and essential banking features such as deposits, withdrawals, PIN updates, and balance checks.

✨ Features
🔹 Account Operations

Create a new account

View all accounts

Delete an account

🔹 Banking Operations

Deposit money

Withdraw money (with balance validation)

Check account balance

Change PIN

🛠️ Technologies Used

Java (Core Java, OOP)

JDBC (Java Database Connectivity)

MySQL

Console-based UI

📁 Project Structure
Library/
│── AccountDAO.java     # Handles all DB operations (CRUD + transactions)
│── ATMMain.java        # Main menu / user interaction
│── DBconnect.java      # MySQL connection class
└── Account.java        # Model class (ID, Name, PIN, Balance)

🗄️ Database Setup
1️⃣ Create a database
CREATE DATABASE atmdb;

2️⃣ Create the accounts table
CREATE TABLE accounts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    holderName VARCHAR(100),
    pin INT,
    balance DOUBLE
);

3️⃣ Update your MySQL config in DBconnect.java
DBconnect.java
"jdbc:mysql://localhost:3306/atmdb", "root", "your-password"

🚀 How to Run (Using Eclipse)
1️⃣ Download & Extract

Download the ZIP file from GitHub

Right-click → Extract All

Open the extracted folder

2️⃣ Import into Eclipse

Open Eclipse IDE

Click File → Import

Select Existing Java Project into Workspace

Choose the extracted project folder

Click Finish

3️⃣ Add MySQL JDBC Driver

Download the MySQL Connector/J (JAR)

In Eclipse → Right-click on your project

Build Path → Add External Archives

Select the downloaded .jar file

4️⃣ Configure MySQL

Start MySQL server

Ensure database/table are created

Verify username/password in DBconnect.java

5️⃣ Run the Project

Right-click ATMMain.java

Click Run As → Java Application

Use the menu to perform ATM operations 🎉

📌 Future Enhancements (Optional)

PIN authentication before each transaction

Transaction history table

GUI version (JavaFX / Swing)

Admin dashboard
