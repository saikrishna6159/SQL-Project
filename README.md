# SQL Developer Internship - Task 1 (E-commerce Domain)

## Description
This repository contains a normalized database schema for an **E-commerce** domain. The deliverables include the SQL DDL script to create tables and constraints, and an ER diagram visualizing entities and relationships.

## Files
- `schema.sql` - SQL script (MySQL-compatible) to create the database and tables with primary/foreign keys, constraints, and indexes.
- `er_diagram.png` - ER diagram image showing tables and relationships.
- `README.md` - This file.

## Domain Overview
Main entities modeled:
- `users` - Customers who place orders.
- `categories` - Product categories (supports parent-child for subcategories).
- `products` - Items for sale with price and stock.
- `addresses` - Multiple shipping addresses per user.
- `orders` - Customer orders linked to users and addresses.
- `order_items` - Line items inside each order linking to products.
- `payments` - Payment records for orders.
- `reviews` - Product reviews by users.

## Normalization & Design Notes
- Schema follows at least 3NF principles: separation of concerns, no repeating groups in tables, atomic columns.
- Surrogate keys (AUTO_INCREMENT) used for primary keys for simplicity and indexing performance.
- Foreign keys maintain referential integrity between tables.
- Indexes added to frequently joined columns for performance (adjust as needed).

## Tools used
- MySQL / MySQL Workbench (for running and testing the DDL)
- Draw.io or similar for alternate ER diagram editing (er_diagram.png generated here programmatically)
- Git and GitHub for submission

## How to use
1. Run `schema.sql` in MySQL Workbench or via MySQL CLI:
   ```sql
   SOURCE schema.sql;
   ```
2. Verify tables created and insert sample data as needed.

## Submission
Upload this repository to your GitHub account and submit the repo link through the provided Google Form.

---
