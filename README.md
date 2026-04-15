ATM Software - Java Banking Simulation
A high-fidelity Java desktop application that simulates the core functionalities of an Automated Teller Machine (ATM). This project demonstrates a strong grasp of Transaction Logic, Data Integrity, and Backend Security protocols.

📌 Key Features
Account Management: Secure login and session handling for users.

Transaction Engine: Logic for deposits, withdrawals, and balance inquiries with real-time database updates.

Database Connectivity: Powered by MySQL using JDBC with SSL support for secure data transmission.

Real-time Data Mapping: Utilizing rs2xml to display transaction history and account details dynamically.

Robust UI: Built using Java Swing/AWT for a seamless banking experience.

📌 Tech Stack
Language: Java (JDK 1.8)

Database: MySQL (Localhost integration)

Build System: Apache Ant

Key Libraries: mysql-connector-j-8.1.0.jar, rs2xml.jar, AbsoluteLayout

📌 Quality Engineering (QE) & Testing Focus
As a QE-focused project, this software highlights critical testing areas:

Transactional Accuracy: Testing for data consistency to ensure that account balances update correctly after every deposit or withdrawal.

Input Validation (BVA): Validating numeric fields for amounts, ensuring the system rejects negative values or amounts exceeding the current balance.

Security Testing: Analyzing the dbConnection class for secure connection strings and SSL parameters.

Exception Handling: Verifying how the system handles "Insufficient Funds" scenarios or database connection failures using try-catch logic.

📌 Project Structure
src/ATM_Software/: Contains the UI forms and the entry point Welcome.java.

src/Database_Connection/: Houses the dbConnection.java for centralized MySQL access.

nbproject/: Core project configuration files.
