# Vehicle Rental System – Database Design & SQL

## 📌 Project Overview

This project is a database design and SQL implementation for a simple **Vehicle Rental System**.  
It demonstrates how to design relational database tables, define relationships using foreign keys, and write SQL queries using JOIN, EXISTS, WHERE, GROUP BY, and HAVING.

The system manages three core entities:

- Users
- Vehicles
- Bookings

The database supports user bookings of vehicles, tracking availability, rental periods, and booking status.

---

## 🗂 Database Schema

### Tables

#### Users

- user_id (Primary Key)
- name
- email (Unique)
- phone
- role (Admin / Customer)

#### Vehicles

- vehicle_id (Primary Key)
- name
- type (car, bike, truck)
- model
- registration_number (Unique)
- rental_price
- status (available, rented, maintenance)

#### Bookings

- booking_id (Primary Key)
- user_id (Foreign Key → Users.user_id)
- vehicle_id (Foreign Key → Vehicles.vehicle_id)
- start_date
- end_date
- status (pending, confirmed, completed, cancelled)
- total_cost

---

## 🔗 Relationships

- One User can have many Bookings.
- One Vehicle can have many Bookings.
- Each Booking is linked to exactly one User and one Vehicle.

---

## 📄 Files Included

| File        | Description                                                              |
| ----------- | ------------------------------------------------------------------------ |
| queries.sql | Contains table creation, sample data insertion, and required SQL queries |
| README.md   | Project documentation                                                    |

---

## 🧪 How to Run

1. Create a database in your SQL environment.
2. Run the `queries.sql` file.
3. Execute each query to see the output.

---

## 👤 Author

Created by: **Anayet**
