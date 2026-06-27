# 📚 Online Bookstore SQL Database Project

A complete SQL database project that simulates an **Online Bookstore Management System**. This project demonstrates database design, SQL querying, joins, aggregations, filtering, and business insights using MySQL.

---

## 📌 Project Overview

The Online Bookstore Database is designed to manage books, customers, and orders in an online bookstore. It showcases the use of SQL for creating relational databases and solving real-world business problems through data analysis.

The project covers:

* Database creation
* Table relationships
* Data management
* SQL queries from Basic to Advanced level
* Business insights using SQL

---

## 🛠️ Technologies Used

* MySQL
* SQL
* MySQL Workbench

---

## 📂 Database Schema

The project contains three tables:

### 📖 Books

Stores information about books.

| Column         | Description      |
| -------------- | ---------------- |
| Book_ID        | Primary Key      |
| Title          | Book Title       |
| Author         | Author Name      |
| Genre          | Book Genre       |
| Published_Year | Publication Year |
| Price          | Book Price       |
| Stock          | Available Stock  |

---

### 👤 Customers

Stores customer information.

| Column      | Description   |
| ----------- | ------------- |
| Customer_ID | Primary Key   |
| Name        | Customer Name |
| Email       | Email Address |
| Phone       | Phone Number  |
| City        | City          |
| Country     | Country       |

---

### 🛒 Orders

Stores customer purchase details.

| Column       | Description               |
| ------------ | ------------------------- |
| Order_ID     | Primary Key               |
| Customer_ID  | Foreign Key               |
| Book_ID      | Foreign Key               |
| Order_Date   | Purchase Date             |
| Quantity     | Number of Books Purchased |
| Total_Amount | Total Order Value         |

---

## 🔗 Database Relationships

* One customer can place multiple orders.
* One book can be ordered multiple times.
* Orders table connects Customers and Books using Foreign Keys.

---

## 📊 SQL Concepts Demonstrated

* Database Creation
* Table Creation
* Primary Keys
* Foreign Keys
* Data Filtering
* Aggregate Functions
* GROUP BY
* ORDER BY
* DISTINCT
* INNER JOIN
* LEFT JOIN
* HAVING Clause
* COALESCE()
* Business Analytics Queries

---

## 📈 Business Problems Solved

### Basic Queries

* Retrieve books by genre
* Find books published after a specific year
* Display customers from a particular country
* View monthly orders
* Calculate total stock
* Find the most expensive book
* Find books with the lowest stock
* Calculate total revenue
* Retrieve high-value orders

---

### Intermediate Queries

* Average book price by genre
* Top 3 most expensive Fantasy books
* Total books sold by genre
* Total books sold by each author

---

### Advanced Queries

* Customers with multiple orders
* Most frequently ordered book
* Cities with high-spending customers
* Customer with highest total spending
* Remaining inventory after fulfilling all orders

---

## 📷 Sample SQL Operations

```sql
-- Find customer who spent the most
SELECT c.customer_id,
       c.name,
       SUM(o.total_amount) AS Total_Spent
FROM Orders o
JOIN Customers c
ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name
ORDER BY Total_Spent DESC
LIMIT 1;
```

```sql
-- Remaining Stock
SELECT
    b.book_id,
    b.title,
    b.stock,
    COALESCE(SUM(o.quantity),0) AS Ordered_Quantity,
    b.stock - COALESCE(SUM(o.quantity),0) AS Remaining_Stock
FROM Books b
LEFT JOIN Orders o
ON b.book_id = o.book_id
GROUP BY b.book_id;
```

---

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience in:

* Relational Database Design
* Writing optimized SQL queries
* Using Joins and Aggregate Functions
* Solving business problems using SQL
* Inventory and Sales Analysis
* Data Retrieval and Reporting

---

## 📁 Project Structure

```
OnlineBookstore-SQL/
│
├── OnlineBookstore.sql
├── Books.csv
├── Customers.csv
├── Orders.csv
├── README.md
```

---

## 🚀 Future Improvements

* Add Stored Procedures
* Create Views
* Implement Triggers
* Add Indexing for query optimization
* Build Power BI Dashboard using this database

---

## 👩‍💻 Author

**Archana Pagare**

Aspiring Data Analyst | SQL | Python | Power BI | Excel | Data Visualization

If you found this project helpful, feel free to ⭐ the repository.
