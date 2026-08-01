# Bank Management System

A robust, Java-based web application designed to handle core banking operations securely and efficiently. 

## 🚀 Features

* **User Authentication:** Secure registration and login system for account holders.
* **Core Banking Operations:** 
  * Deposit funds safely.
  * Withdraw funds with balance validation.
  * Transfer money between accounts.
* **Transaction Tracking:** Comprehensive transaction history generation for users.
* **Admin Control:** Dedicated admin panel and login for bank staff to monitor and manage user activity.
* **Database Integration:** Persistent data storage using JDBC connections.

## 🛠️ Tech Stack

* **Backend:** Java, Servlets (`javax.servlet`)
* **Frontend:** JSP / HTML / CSS (Hosted in `webapp` directory)
* **Database Connection:** JDBC (`DBUtil.java`)
* **Build/Deployment:** Apache Tomcat (Recommended)

## 📁 Project Structure

* `src/main/java/com/bank`: Contains all the core Java Servlets (`LoginServlet`, `DepositServlet`, `TransferServlet`, etc.) and database utilities (`DBUtil`).
* `webapp`: Contains the frontend user interface files.
