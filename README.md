# MyShopDB: E-Commerce Store Database Guide

This README.md provides a step-by-step guide to understanding, setting up, and using the **MyShopDB** relational database for an online e-commerce store. The database is designed for a real-world retail scenario, supporting features like customer management, product cataloging, order processing, shopping carts, and product reviews. It uses MySQL and follows best practices for normalization (up to 3NF), constraints, and relationships.

The schema includes well-structured tables with primary keys, foreign keys, NOT NULL/UNIQUE constraints, and appropriate relationships (one-to-one, one-to-many, many-to-many). Save the SQL code as `myshopdb.sql` and execute it in MySQL to create the database.

## Table of Contents
- [Overview](#overview)
- [Database Schema](#database-schema)
- [Relationships](#relationships)
- [Setup Instructions](#setup-instructions)
- [Usage Examples](#usage-examples)
- [Best Practices & Notes](#best-practices--notes)

## Overview
**Use Case**: An online store (e.g., "MyShop") where customers browse products, add items to a cart, place orders, and leave reviews. Key goals:
- Efficient data storage with minimal redundancy.
- Support for transactions (e.g., orders with items).
- Scalability via indexes.
- Data integrity through constraints (e.g., prices can't be negative).

**Key Features**:
- Customer registration and order history.
- Product categorization and inventory tracking.
- Shopping cart for active sessions.
- Order fulfillment with status tracking.
- User-generated reviews.

**Normalization Level**: Tables are in 3NF to reduce redundancy and anomalies.

## Database Schema
The database consists of 8 core tables. Here's a summary:

| Table Name       | Purpose | Primary Key(s) | Key Columns | Constraints |
|------------------|---------|----------------|-------------|-------------|
| **customers**   | Stores customer info. | `customer_id` (AUTO_INCREMENT) | `first_name`, `last_name`, `email` (UNIQUE), `phone` | NOT NULL on names/email; timestamps for audit. |
| **categories**  | Organizes products (e.g., "Electronics"). | `category_id` (AUTO_INCREMENT) | `name` (UNIQUE), `description` | Timestamps for creation. |
| **products**    | Product catalog with inventory. | `product_id` (AUTO_INCREMENT) | `name`, `price` (DECIMAL, >=0), `stock_quantity` (>=0), `category_id` | FK to categories; CHECK for price/stock; `is_active` flag. |
| **orders**      | Tracks customer orders. | `order_id` (AUTO_INCREMENT) | `customer_id`, `order_date`, `status` (ENUM), `total_amount` (>=0), `shipping_address`, `payment_method` (ENUM) | FK to customers; CASCADE delete. |
| **order_items** | Line items for orders (junction). | Composite: `(order_id, product_id)` | `quantity` (>0), `unit_price` (>=0), `subtotal` (GENERATED) | FKs to orders/products; RESTRICT on product delete. |
| **reviews**     | Customer feedback on products. | `review_id` (AUTO_INCREMENT) | `product_id`, `customer_id`, `rating` (1-5), `comment` | UNIQUE per customer/product; FKs to products/customers; CASCADE delete. |
| **shopping_carts** | Active shopping sessions per customer. | `cart_id` (AUTO_INCREMENT) | `customer_id` (UNIQUE) | One-to-one with customers; CASCADE delete. |
| **cart_items**  | Items in a customer's cart. | Composite: `(cart_id, product_id)` | `quantity` (>0) | FKs to carts/products; CASCADE delete. |

**Indexes** (for performance):
- On `products.category_id`, `orders.customer_id/order_date`, `reviews.product_id/customer_id`.

## Relationships
The schema implements standard ERD relationships:

| Relationship Type | Entities Involved | Implementation | Cardinality Example |
|-------------------|-------------------|----------------|---------------------|
| **One-to-Many**  | Customer → Orders | FK `customer_id` in `orders` | One customer can have many orders. |
| **One-to-Many**  | Category → Products | FK `category_id` in `products` | One category has many products. |
| **Many-to-Many** | Order ↔ Product | Junction: `order_items` | An order can have many products; a product can be in many orders. |
| **Many-to-Many** | Customer ↔ Product (via reviews) | Junction: `reviews` with UNIQUE constraint | A customer can review many products; a product can have many reviews. |
| **One-to-One**   | Customer → Shopping Cart | FK `customer_id` (UNIQUE) in `shopping_carts` | Each customer has one active cart. |
| **One-to-Many**  | Cart → Products | FKs in `cart_items` | One cart holds many products. |

- **ON DELETE/UPDATE**: Mostly CASCADE for related records (e.g., deleting a customer removes their orders); RESTRICT for products to prevent accidental inventory loss.

## Setup Instructions
Follow these steps to deploy the database:

1. **Install MySQL**: Ensure MySQL 8.0+ is installed (e.g., via Homebrew on macOS: `brew install mysql`, or download from [mysql.com](https://dev.mysql.com/downloads/)).

2. **Launch MySQL Server**: Start the server (e.g., `mysql.server start` or via services).

3. **Connect to MySQL**: Open a terminal and log in as root:
   ```
   mysql -u root -p
   ```

4. **Create & Load Database**:
   - Copy the SQL from `myshopdb.sql`.
   - Paste/execute it in the MySQL shell. This runs:
     - `CREATE DATABASE MyShopDB;`
     - `USE MyShopDB;`
     - All `CREATE TABLE` statements with constraints.
     - Indexes at the end.

5. **Verify Setup**:
   ```sql
   SHOW DATABASES;  -- Should list MyShopDB
   USE MyShopDB;
   SHOW TABLES;     -- Lists all 8 tables
   DESCRIBE customers;  -- View structure of a table
   ```

6. **Optional: Seed Data**: Add sample data for testing (see Usage Examples below).

## Usage Examples
Here are practical SQL queries to interact with the database. Assume you're connected to `MyShopDB`.

### 1. Insert Sample Data
```sql
-- Add categories
INSERT INTO categories (name, description) VALUES
('Electronics', 'Gadgets and devices'),
('Books', 'Printed and digital books');

-- Add a customer
INSERT INTO customers (first_name, last_name, email, phone) VALUES
('John', 'Doe', 'john@example.com', '123-456-7890');

-- Add a product
INSERT INTO products (name, description, price, stock_quantity, category_id) VALUES
('Laptop Pro', 'High-end laptop', 999.99, 50, 1);

-- Add a cart for the customer
INSERT INTO shopping_carts (customer_id) VALUES (1);

-- Add item to cart
INSERT INTO cart_items (cart_id, product_id, quantity) VALUES (1, 1, 1);

-- Place an order
INSERT INTO orders (customer_id, status, total_amount, shipping_address, payment_method) VALUES
(1, 'pending', 999.99, '123 Main St, City', 'credit_card');

-- Add order item
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
(1, 1, 1, 999.99);

-- Add a review
INSERT INTO reviews (product_id, customer_id, rating, comment) VALUES
(1, 1, 5, 'Great product!');
```

### 2. Common Queries
- **Get all products in a category**:
  ```sql
  SELECT p.name, p.price FROM products p
  INNER JOIN categories c ON p.category_id = c.category_id
  WHERE c.name = 'Electronics';
  ```

- **View a customer's order history**:
  ```sql
  SELECT o.order_id, o.order_date, o.total_amount, o.status
  FROM orders o
  WHERE o.customer_id = 1;
  ```

- **List cart contents**:
  ```sql
  SELECT p.name, ci.quantity, (ci.quantity * p.price) AS total
  FROM cart_items ci
  INNER JOIN products p ON ci.product_id = p.product_id
  INNER JOIN shopping_carts sc ON ci.cart_id = sc.cart_id
  WHERE sc.customer_id = 1;
  ```

- **Average rating per product**:
  ```sql
  SELECT p.name, AVG(r.rating) AS avg_rating
  FROM products p
  LEFT JOIN reviews r ON p.product_id = r.product_id
  GROUP BY p.product_id, p.name;
  ```

- **Update stock after order** (use in a transaction):
  ```sql
  UPDATE products SET stock_quantity = stock_quantity - 1 WHERE product_id = 1;
  ```

### 3. Advanced: Transaction for Order Placement
```sql
START TRANSACTION;
-- Insert order and items...
-- Update stock...
-- Update cart (clear it)...
COMMIT;  -- Or ROLLBACK on error
```

## Best Practices & Notes
- **Security**: Use hashed passwords (extend `customers` with a `password_hash` column). Restrict user privileges (e.g., GRANT SELECT/INSERT on specific tables).
- **Performance**: Indexes are added for common joins/filters. For large-scale, consider partitioning `orders` by date.
- **Backup**: Use `mysqldump --databases MyShopDB > backup.sql` for exports.
- **Extensions**: Add tables for payments, shipping providers, or promotions as needed.
- **Testing**: Use tools like MySQL Workbench for ERD visualization or phpMyAdmin for GUI management.
- **Limitations**: This is a foundational schema—real apps need triggers/views for complex logic (e.g., auto-calculate `total_amount`).

For questions or expansions, refer to MySQL docs or extend the schema. Happy shopping! 🛒
