# 🎉 Smart Event Management System (MySQL)

![MySQL](https://img.shields.io/badge/Database-MySQL-blue?style=for-the-badge&logo=mysql)
![SQL](https://img.shields.io/badge/Language-SQL-orange?style=for-the-badge&logo=sqlite)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview
The **Smart Event Management System** is a relational database project built using **MySQL**. It is designed to streamline the process of organizing events, managing venues, handling attendee registrations, booking tickets, and tracking payments. 

This project demonstrates end-to-end database design, normalization, constraints, sample data insertion, and a wide variety of analytical SQL queries.

---

## 🎯 Objectives & Features
* 🏛️ **Manage Venues & Organizers:** Store and track venue capacities, locations, and event organizer contact details.
* 📅 **Event Scheduling:** Create, update, delete, and search events with dynamic seat availability and ticket pricing.
* 🎟️ **Ticket Booking System:** Track attendee bookings with statuses (`Confirmed`, `Pending`, `Cancelled`).
* 💳 **Payment Tracking:** Monitor ticket payment statuses (`Success`, `Pending`, `Failed`) and calculate total event revenue.
* 📊 **Advanced Data Analytics:** Utilize Joins, Subqueries, Aggregations, Views, Indexes, and Conditional Logic (`CASE`) for actionable insights.

---

## 🗄️ Database Schema & Relationships

The database (`smart_event_management`) consists of **6 interconnected tables**:

| Table Name | Description | Primary Key | Foreign Keys |
| :--- | :--- | :--- | :--- |
| **`Venues`** | Stores venue details (name, location, capacity) | `venue_id` | — |
| **`Organizers`** | Stores organizer details (name, email, phone) | `organizer_id` | — |
| **`Attendees`** | Stores registered user information | `attendee_id` | — |
| **`Events`** | Stores event schedules, pricing, and seat counts | `event_id` | `venue_id`, `organizer_id` |
| **`Tickets`** | Tracks ticket bookings made by attendees | `ticket_id` | `event_id`, `attendee_id` |
| **`Payments`** | Records payment transactions for booked tickets | `payment_id` | `ticket_id` |

### 🔗 Entity Relationship Summary
* **One-to-Many:** One `Venue` can host multiple `Events`.
* **One-to-Many:** One `Organizer` can manage multiple `Events`.
* **One-to-Many:** One `Attendee` can book multiple `Tickets`.
* **One-to-Many:** One `Event` can have multiple `Tickets` booked.
* **One-to-One / Many:** Each `Ticket` is linked to a `Payment` record.

---

## 🛠️ SQL Concepts Covered in This Project

This repository includes practical implementations of the following SQL operations:
1. **DDL (Data Definition Language):** `CREATE TABLE`, `DROP TABLE`, `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `ENUM`, and `AUTO_INCREMENT` constraints.
2. **DML & CRUD Operations:** `INSERT`, `SELECT`, `UPDATE`, and `DELETE` queries for managing events.
3. **Filtering & Sorting:** `WHERE`, `AND`, `OR`, `NOT`, `BETWEEN`, `LIKE`, and `ORDER BY`.
4. **Aggregate Functions & Grouping:** `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`, `GROUP BY`, and `HAVING`.
5. **SQL Joins:** `INNER JOIN` and `LEFT JOIN` across multiple tables to generate comprehensive booking and revenue reports.
6. **Subqueries:** Scalar subqueries, `IN`, and `NOT EXISTS` to find above-average priced events or events with zero bookings.
7. **Built-in Functions & CASE Expressions:** String functions (`UPPER()`, `LENGTH()`), Date functions (`CURDATE()`, `DATE_ADD()`, `DATE_SUB()`, `MONTH()`), and `CASE` statements to categorize ticket prices (`Expensive`, `Medium`, `Affordable`).
8. **Database Optimization:** Creating a `VIEW` (`Event_Report`) for simplified reporting and `INDEX` (`idx_event_name`, `idx_booking_date`) for faster query execution.

---

## 🚀 How to Run This Project

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/Smart-Event-Management-System-MySQL.git
   ```
2. **Open MySQL Workbench** (or any MySQL client/terminal).
3. **Create the Database:**
   ```sql
   CREATE DATABASE smart_event_management;
   USE smart_event_management;
   ```
4. **Run the SQL Script:**
   Open the `Smart_Event_Management_System_MySQL.sql` file and execute all queries to create tables, insert sample data, and test the analytical queries.

---

## 📂 Repository Structure
```text
├── Smart_Event_Management_System_MySQL.sql   # Complete SQL schema, sample data & queries
└── README.md                                 # Project documentation
```

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to fork this repository and submit a pull request.

---

⭐ **If you found this project helpful, don't forget to give it a star on GitHub!**
