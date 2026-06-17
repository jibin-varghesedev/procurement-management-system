![Status](https://img.shields.io/badge/status-In%20Development-yellow)
# 🏛 Procurement Management System

A **Ruby on Rails** based Procurement Management System designed to demonstrate enterprise procurement workflows such as vendor management, product catalog management, tender lifecycle, role-based access control, and REST API development.

> **Note**
>
> This repository is a **portfolio/demo project** created to showcase backend architecture, Ruby on Rails development, database design, and REST API implementation. It is **not** affiliated with or derived from any proprietary client or employer application.

---

# 📌 Overview

The Procurement Management System simulates a procurement platform where organizations can manage vendors, products, procurement requests, tenders, and purchase orders through a secure web application.

The objective of this project is to demonstrate best practices in:

* Backend Development
* Database Design
* RESTful APIs
* Authentication & Authorization
* Dockerized Deployment
* Enterprise Application Architecture

---

# 🚀 Features

## Vendor Management

* Vendor Registration
* Vendor Profile Management
* Vendor Status Tracking

## Product Management

* Product Catalog
* Category Management
* Product Search
* Product Approval Workflow

## Procurement

* Purchase Requests
* Tender Creation
* Bid Submission
* Bid Evaluation
* Purchase Order Management

## User Management

* User Registration
* Login & Logout
* Role-Based Access Control (RBAC)
* Profile Management

## Dashboard

* Procurement Summary
* Vendor Statistics
* Order Tracking
* Procurement Analytics

---

# 🛠 Tech Stack

| Category         | Technology                         |
| ---------------- | ---------------------------------- |
| Backend          | Ruby on Rails                      |
| Database         | MySQL / PostgreSQL                 |
| Frontend         | Bootstrap, JavaScript, HTML5, CSS3 |
| API              | RESTful APIs                       |
| Authentication   | Devise / JWT (optional)            |
| Containerization | Docker                             |
| Version Control  | Git & GitHub                       |

---

# 🏗 Architecture

```text
Client
      │
      ▼
Ruby on Rails Application
      │
      ├── Authentication
      ├── Vendor Module
      ├── Product Module
      ├── Procurement Module
      ├── Tender Module
      ├── Purchase Orders
      └── Reporting
      │
      ▼
MySQL / PostgreSQL
```

---

# 📂 Project Structure

```text
app/
config/
db/
lib/
public/
storage/
spec/
docker/
README.md
Gemfile
```

---

# 🔐 Security

* Secure Authentication
* Password Encryption
* Role-Based Authorization (RBAC)
* Strong Parameters
* CSRF Protection
* Input Validation

---

# 📡 REST API Modules

* Authentication API
* Vendor API
* Product API
* Procurement API
* Tender API
* Purchase Order API

---

# 🐳 Docker Support

The application can be containerized using Docker for local development and deployment.

---

# ⚡ Database Optimization

This project demonstrates common optimization techniques such as:

* Proper Database Indexing
* Efficient ActiveRecord Queries
* Eager Loading
* Pagination
* Query Optimization

---

## 🚧 Planned Enhancements

- Redis caching
- Sidekiq background jobs
- Docker Compose improvements
- GitHub Actions CI/CD
- AWS deployment guide

---

# 🎯 Learning Objectives

This project demonstrates practical knowledge of:

* Ruby on Rails
* MVC Architecture
* REST API Development
* Authentication & Authorization
* Database Design
* Docker
* Git
* Agile Development

---

# ⚠ Disclaimer

This project is intended for educational and portfolio purposes only. It is an original implementation inspired by common enterprise procurement workflows and does **not** contain proprietary code, business logic, or confidential information from any employer or client.

---

# 👨‍💻 Author

**Jibin Varghese**

Backend Engineer | Ruby on Rails Developer

GitHub: https://github.com/jibin-varghesedev
