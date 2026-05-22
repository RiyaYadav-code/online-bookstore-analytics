# 📚 Online Book Store Database Analytics System

An end-to-end relational database management system (RDBMS) built to analyze retail bookstore transaction pipelines, evaluate inventory velocities, and calculate corporate financial profit yields.

---

## 🛠️ Tech Stack & Architecture
* **Database Engine:** MySQL
* **Environment:** MySQL Engine & Workbench
* **Project Architecture:** Relational Schema Design, Automated Bulk Data Streaming, and Native Datetime Type Structuring.

---

## 📁 Repository Directory Structure
* `books.csv`: Raw data catalog dimension containing pricing, genres, and stock tracking levels.
* `customers.csv`: Profile records of registered customers across global geographical regions.
* `riya_orders.csv`: Real-world structured transactional database logs.
* `riya_bookstore_project.sql`: Consolidated executable production script managing schemas, automated data loading, and business logic execution.

---

## 📈 Key Portfolio Analytics Delivered
This project implements a dual-metric business model tracking bookstore operational health through **20 analytical queries** split between basic structural metrics and advanced business intelligence:

### 1. Inventory Volume Performance Metrics
* **Sales Velocity Tracking:** Evaluating individual transaction quantities sold per book genre to identify market demand.
* **Stock Risk Management:** Formulating active inventory thresholds to systematically flag low-stock risks before stockouts occur.

### 2. Financial Revenue Performance Metrics
* **Gross Profit Yields:** Calculating precise gross currency margins and financial returns across catalog product groups.
* **Customer Lifetime Value (CLV):** Segmenting and identifying high-value customers through transactional aggregation workflows.

---

## 💻 Featured Advanced Analytics Queries

Below are examples of the complex business logic queries implemented within the production script:

### Query 1: Genre Evaluation by Volume and Gross Revenue Yields
* **Objective:** Determine which book categories drive the highest physical volume vs. actual monetary revenue to optimize store shelf space.
```sql
SELECT 
    b.Genre, 
    SUM(o.Quantity) AS Total_Books_Sold,
    SUM(o.Total_Amount) AS Total_Revenue
FROM riya_orders o
JOIN books b ON o.Book_ID = b.Book_id
GROUP BY b.Genre
ORDER BY Total_Revenue DESC;
