📦 E-commerce Store Database
📖 Overview

This project is a relational database management system (RDBMS) implemented in MySQL.
It models a small E-commerce Store, supporting users, products, orders, payments, reviews, and inventory tracking.

The database demonstrates:

✅ Proper normalization (1NF → 3NF).

✅ Use of primary keys, foreign keys, unique constraints, and check constraints.

✅ Examples of one-to-one, one-to-many, and many-to-many relationships.

🎯 Features & Schema Highlights

Users & Profiles

Users table stores basic user info.

UserProfiles (1:1) stores optional extended details.

Products & Categories

Products belong to categories (Products → Categories).

Products can have many tags (M:N via ProductTags).

Inventory table tracks stock (1:1 with products).

Orders & Payments

Orders linked to users (1:N).

Each order contains many items (M:N via OrderItems).

Payments table has a strict 1:1 relation with Orders.

Addresses

Users can store multiple shipping/billing addresses.

Reviews & Wishlists

Users can leave reviews on products.

Users can create wishlists and add products to them.

📊 ERD Diagram
erDiagram
    Users ||--|| UserProfiles : "has"
    Users ||--o{ Orders : "places"
    Users ||--o{ Addresses : "owns"
    Users ||--o{ Wishlists : "creates"
    Users ||--o{ ProductReviews : "writes"

    Orders ||--o{ OrderItems : "contains"
    Orders ||--|| Payments : "has"

    Categories ||--o{ Products : "categorizes"
    Products ||--|| Inventory : "tracked in"
    Products ||--o{ OrderItems : "ordered in"
    Products ||--o{ ProductReviews : "reviewed by"
    Products ||--o{ ProductTags : "tagged with"
    Products ||--o{ WishlistItems : "added to"

    Tags ||--o{ ProductTags : "labels"
    Wishlists ||--o{ WishlistItems : "holds"

🗂️ File Structure
ecommerce_store/
│
├── final-project.sql   # Main SQL file with CREATE DATABASE and CREATE TABLEs
├── README.md      # Documentation

⚙️ How to Run

Open MySQL Workbench or CLI.

Run the SQL script:

SOURCE path/to/final-project.sql;


The database ecommerce_store will be created with all tables and relationships.

📌 Assignment Deliverables

According to the requirements:

CREATE DATABASE statement ✅

CREATE TABLE statements ✅

Relationship constraints (PK, FK, UNIQUE, NOT NULL) ✅


🔗 Relationships Summary

1:1 → Users ↔ UserProfiles, Products ↔ Inventory, Orders ↔ Payments

1:N → Users → Orders, Categories → Products, Users → Addresses, Products → Reviews

M:N → Orders ↔ Products (via OrderItems), Products ↔ Tags (via ProductTags), Wishlists ↔ Products (via WishlistItems)

✅ Example Extension (Optional)

If you want to test:

-- Insert a sample category
INSERT INTO Categories (name, description) VALUES ('Electronics', 'Electronic devices and gadgets');

-- Insert a product
INSERT INTO Products (sku, name, price, category_id) 
VALUES ('LAP123', 'Laptop', 1200.00, 1);

-- Insert a user
INSERT INTO Users (email, password_hash, first_name, last_name) 
VALUES ('john@gmail.com', 'hashed_password', 'John', 'Doe');

-- Create an order for the user
INSERT INTO Orders (user_id, subtotal, total) VALUES (1, 1200.00, 1200.00);

📜 License

This project is licensed under the MIT License – you are free to use, modify, and distribute it with attribution.

MIT License

Copyright (c) 2025 Daniel Yaw Dadzie

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
