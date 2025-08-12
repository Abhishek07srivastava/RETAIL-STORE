Got it — you want a **clean, GitHub-style README** like I gave you before for your other project.
Here’s the refined one for your **Online Retail Store Database**:

---

````markdown
# 🛒 Online Retail Store Database

This project is a **MySQL database** for managing an online retail store, including **products**, **customers**, **orders**, and **order items**.  
It demonstrates database creation, normalization, and query writing to generate meaningful business reports.

---

## 📌 Features
- Create and manage **Products**, **Customers**, **Orders**, and **Order Items**
- Run SQL queries for:
  - Order history with total amounts
  - Top-selling products
  - Low-stock alerts
  - Total sales by category
- Uses **JOINs**, **GROUP BY**, and **Aggregate Functions**
- Well-structured and normalized schema

---

## 🛠️ Technologies Used
- **MySQL** – Relational database
- **SQL** – Query language for data handling

---

## 📂 Database Schema
**Tables:**
1. **customers** – Customer details (ID, name, email, city)
2. **products** – Product details (ID, name, category, price, stock)
3. **orders** – Order details (ID, customer, date)
4. **order_items** – Product quantities linked to orders

**Relationships:**
- One customer → many orders
- One order → many products (via `order_items`)
- One product → many orders

---

## 🚀 Setup Instructions
1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/online-retail-store-db.git
   cd online-retail-store-db
````

2. **Run the SQL script in MySQL**

   ```sql
   SOURCE retail_store.sql;
   ```

3. **Verify**

   ```sql
   SHOW TABLES;
   ```

---

## 📊 Sample Queries

**1️⃣ Orders with Customer Name & Total Amount**

```sql
SELECT o.order_id, c.name AS customer_name, o.order_date,
       SUM(p.price * oi.quantity) AS total_amount
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id
GROUP BY o.order_id, c.name, o.order_date;
```

**2️⃣ Top-Selling Products**

```sql
SELECT p.name, SUM(oi.quantity) AS total_sold
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.name
ORDER BY total_sold DESC;
```

**3️⃣ Low-Stock Products**

```sql
SELECT * FROM products
WHERE stock < 50;
```

**4️⃣ Total Sales by Category**

```sql
SELECT p.category, SUM(p.price * oi.quantity) AS total_sales
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.category;
```

---

## 📈 Skills Gained

* Database design & normalization
* Writing optimized SQL queries
* Using `JOIN`s, `GROUP BY`, and aggregate functions
* Creating reports from relational data

---

## 📜 License

This project is licensed under the [MIT License](LICENSE).

```

---

If you want, I can also **add an ER diagram** inside this README so it looks more complete and professional for GitHub. That way, anyone viewing your repo will instantly understand the database structure.
```
