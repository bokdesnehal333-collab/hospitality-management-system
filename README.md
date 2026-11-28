# Hospitality Management System (SQL Project)

## Project Overview

The **Hospitality Management System** is a MySQL project designed to organize hotel-related information and explore operational data such as customer bookings, reservations, room details, invoices, additional services, payments, and customer satisfaction.

The project uses SQL to create relational tables, insert sample records, and run queries to answer basic business questions.

## Objectives

- Store customer and hotel reservation information in a structured database.
- Track booking channels, room types, and length of stay.
- Record invoices, additional services, and payment methods.
- Explore monthly customer activity and payment-related trends.
- Review customer satisfaction ratings.

## Tools Used

- **MySQL** – database creation, data storage, and querying
- **SQL** – table creation, data insertion, joins, aggregations, and analysis

## Database

Database name: `hospitality_management_system`

The SQL script creates the following tables:

| Table | Purpose |
|---|---|
| `customer` | Customer names, gender, and phone numbers |
| `Booking` | Booking type, booking date, and customer reference |
| `Reservation` | Check-in/check-out dates, number of days, and booking/customer references |
| `Room` | Room number, room type, bed type, occupancy, price, and reservation/customer references |
| `Address` | Customer address details |
| `Invoice` | Invoice number, reservation reference, and customer reference |
| `line` | Services and quantities recorded against invoices/reservations |
| `Services` | Service names and service costs |
| `Transactions` | Payment method, payment date, invoice, and customer references |
| `Satisfaction` | Customer satisfaction level linked to a transaction |

## Analysis Questions

The SQL file includes queries to explore:

1. **Number of customers per month** – counts reservations by check-in month.
2. **Total sales per month** – attempts to calculate room charges and service charges by payment month.
3. **Average satisfaction rating per month** – calculates the average satisfaction level by payment month.

These queries use SQL aggregate functions such as `COUNT()`, `SUM()`, and `AVG()`, along with `MONTH()` and `GROUP BY`.

## How to Run the Project

1. Install and open MySQL (for example, MySQL Command Line Client or MySQL Workbench).
2. Open the file `Hospitality Management System(3).sql`.
3. Execute the script to create the database, tables, and sample records.
4. Run the analysis queries at the end of the script.
5. Explore the tables using queries such as:

```sql
USE hospitality_management_system;

SHOW TABLES;

SELECT * FROM customer;
SELECT * FROM Booking;
SELECT * FROM Reservation;
```

## Repository Structure

```text
Hospitality-Management-System/
│
├── Hospitality Management System(3).sql
└── README.md
```

## Notes

- The script contains sample hotel data dated mainly from 2018.
- The SQL file includes repeated `INSERT` statements for some initial invoice records. If you execute the script more than once, duplicate records may be inserted unless the tables are cleared or recreated.
- Before using the monthly sales query for reporting, verify the joins between `Room`, `Reservation`, and `Invoice`. The current query does not explicitly join `Room` to `Reservation`, which can produce an incorrect sales total.
- The project is a learning and portfolio exercise; the sample data should not be treated as live hotel information.

## Skills Demonstrated

- Relational database and table creation
- SQL data insertion and retrieval
- Aggregate functions: `COUNT()`, `SUM()`, and `AVG()`
- Grouping and sorting data
- Working with dates using `MONTH()`
- Querying data across multiple tables

---

*Created as a SQL learning project to explore hotel booking, reservation, billing, payment, and customer satisfaction data.*
