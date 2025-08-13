# Atmatic Java Project

**Atmatic** is a Java-based application that integrates with MySQL to manage user accounts, authentication, and various operations (e.g., transactions, admin controls).  
It is designed as a console/GUI hybrid (depending on configuration) and demonstrates core Java concepts such as JDBC, modular programming, and object-oriented design.

---

## 📌 Features

- **User Authentication** (`Login.java`, `Pin.java`)
- **Admin Panel** (`Admin.java`)
- **User Management** (`AddUser.java`)
- **Operations / Transactions** (`Operations.java`, `Statements.java`)
- **Database Management** via `SQLManage.java`
- **Status and Navigation Screens** (`Success.java`, `Fail.java`, `Home.java`, `Quick.java`)
- **Reusable Utilities** (`Commons.java`)
- **Application Entry Point** (`main.java`)
- **MySQL Integration** using `mysql-connector-java-8.0.29.jar`

---

## 🛠 Prerequisites

Before running the project, ensure you have:

- **Java Development Kit (JDK)** — Version 8 or later
- **MySQL Server** — Installed and running
- **MySQL Connector/J** — Already included in `lib/`

---

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/mannatsood08/Atmatic-java-project.git
   cd Atmatic-java-project
 
   2.Set up the MySQL database
   CREATE DATABASE atmatic_db;
USE atmatic_db;
-- Create required tables here (users, transactions, etc.)

📂 Project Structure
mathematica
Copy
Edit
Atmatic-java-project/
├── src/
│   ├── Admin.java
│   ├── AddUser.java
│   ├── Operations.java
│   ├── Statements.java
│   ├── SQLManage.java
│   ├── Login.java
│   ├── Pin.java
│   ├── Commons.java
│   ├── Success.java
│   ├── Fail.java
│   ├── Home.java
│   ├── Quick.java
│   └── main.java
├── lib/
│   └── mysql-connector-java-8.0.29.jar
├── bin/             # Compiled files
└── README.md

