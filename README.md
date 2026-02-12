#📦 Smart Inventory Manager

A robust Desktop Application for inventory management built with Java Swing and MySQL. This project demonstrates full CRUD (Create, Read, Update, Delete) operations, database connectivity via JDBC, and a dynamic user interface.

🚀 Features
Real-time Dashboard: View all products in a dynamic JTable.

Dynamic Update: Edit product details directly within the table cells; changes are automatically synced to the database.

Inventory Control: Easily add new products or delete existing ones via the intuitive form.

SQL Injection Protection: Uses PreparedStatement for all database interactions to ensure security.

Focus-Lost Persistence: Automatically saves edits even if the window is closed during an active cell edit.

🛠️ Tech Stack
Language: Java (JDK 11+)

UI Framework: Swing

Database: MySQL

Driver: JDBC MySQL Connector/J

Architecture: Layered Architecture (Models, Repositories, View)

📋 Prerequisites
Before running the project, ensure you have:

MySQL Server (e.g., via XAMPP or MySQL Workbench).

Java JDK installed.

MySQL Connector/J library added to your project's classpath.

⚙️ Setup & Installation
Database Setup: Create a database named Smart-Inventory and execute the following SQL:

SQL

CREATE TABLE product (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DOUBLE NOT NULL,
    category VARCHAR(50),
    quantity INT NOT NULL
);
Configuration: Open DBConnection.java and update the database credentials (username/password) if necessary.

Run: Compile and run Main.java or Interface.java.
