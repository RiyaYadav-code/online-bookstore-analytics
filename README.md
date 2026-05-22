# 📚 Online Book Store Database Analytics System

An automated database management and business intelligence analytics pipeline for an online retail bookstore.

## 🛠️ Tech Stack & Architecture
* **Database Engine:** MySQL
* **Deployment/Environment:** Docker Ecosystem (`/docker-entrypoint-initdb.d/`)
* **Analytics Tools:** SQL Workbench, Microsoft Power BI

---

## 📈 Key Metrics Tracked
This repository contains a dual-metric business model analyzing bookstore operational health:

1. **Inventory Volume Performance Metrics:** Evaluates category sales velocity based on individual physical transaction quantities sold per genre.
2. **Financial Revenue Performance Metrics:** Tracks actual profitability and gross profit yields across catalog product groups.

---

## 📂 Repository File Guide
* `books.csv`: Raw catalog dimensions (pricing, genres, stocks).
* `customers.csv`: Registered user data profiles.
* `riya_orders.csv`: Transaction logs containing order quantities.
* `riya_bookstore_project.sql`: Production script initializing schemas, automating raw file loading, and executing 20 comprehensive business queries.
