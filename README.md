# 📚 Library Management System — SQL Analysis

A structured SQL project that models a real-world Library Management System using relational database design. This project demonstrates multi-table joins, aggregation, and data-driven insights to solve common library management challenges.

---

## 📌 Project Overview

Libraries handle large volumes of data related to books, borrowers, branches, and loans. Manual record-keeping creates inefficiencies — delayed overdue tracking, inaccurate stock reporting, and poor borrower management.

This project replaces those manual processes with a normalized relational database and SQL queries that answer critical business questions instantly.

---

## 🗂️ Database Schema

The database consists of **6 tables**:

| Table | Description |
|-------|-------------|
| `BOOK` | Stores book titles and publisher details |
| `BOOK_AUTHORS` | Maps books to their authors |
| `BOOK_COPIES` | Tracks number of copies per book at each branch |
| `BOOK_LOANS` | Records loan transactions with due and return dates |
| `LIBRARY_BRANCH` | Stores branch names and addresses |
| `BORROWER` | Holds borrower names, addresses, and contact info |

> Tables are linked via **foreign keys** to ensure referential integrity across the entire system.

---

## 🔍 SQL Queries

### Query 1 — Branch-Specific Copy Count
> How many copies of *"The Lost Tribe"* are owned by the **Sharpstown** branch?

### Query 2 — Cross-Branch Copy Distribution
> How many copies of *"The Lost Tribe"* are owned by **each** library branch?

### Query 3 — Inactive Borrower Detection
> Retrieve the names of all borrowers who **do not have any books checked out**.

### Query 4 — Overdue Loan Lookup
> For books loaned from **Sharpstown** with a due date of **2/3/18**, retrieve the book title, borrower's name, and address.

### Query 5 — Branch-Wise Loan Volume
> For each library branch, retrieve the branch name and **total number of books loaned out**.

### Query 6 — High-Usage Borrower Identification
> Retrieve names, addresses, and book counts for borrowers with **more than 5 books** checked out.

### Query 7 — Author-Specific Inventory at a Branch
> For each book by **Stephen King**, retrieve the title and number of copies at the **Central** branch.

---

## 💡 Key Insights

- **Branch-level inventory** can be checked instantly for any book at any location
- **Cross-branch distribution** reveals where stock is concentrated and where gaps exist
- **Inactive borrowers** are identifiable in a single query using LEFT JOIN + NULL filter
- **Due-date filtering** enables proactive overdue management before books are lost
- **Branch loan volume** highlights which locations need more resources or staff
- **Heavy borrowers** (5+ books) can be flagged to enforce fair lending limits

---

## ✅ Conclusion

This project demonstrates how a well-designed relational database can bring structure, speed, and accuracy to library operations. Using SQL for inventory tracking, loan monitoring, and borrower analysis eliminates manual errors and enables data-driven decision-making.

---

## 🚀 Recommendations

- 🔔 Automated overdue reminders via email/SMS
- 🔐 Role-based access control for staff and members
- 🔎 Online catalogue search for book discovery
- 📊 Management dashboards for real-time reporting
- 📷 Barcode / QR scanning for faster book issue and return
- 💾 Scheduled backups and security protocols

---

## 🛠️ Tools & Technologies

- **SQL** — Database querying and analysis
- **Relational Database Design** — Normalization, foreign keys, ER modeling
- **Concepts Used** — JOIN, LEFT JOIN, GROUP BY, HAVING, COUNT, WHERE, NULL filtering

---


---

> ⭐ If you found this project useful, feel free to star the repository!
