# FoodConnect - System Architecture

## Introduction

FoodConnect follows a modern three-tier architecture.

The application is divided into three main layers:

1. Presentation Layer (Frontend)
2. Application Layer (Backend)
3. Data Layer (Database)

Each layer has its own responsibility and communicates with the other layers through APIs.

---

# High-Level Architecture

Customer
        │
        ▼
React Frontend
        │
 REST API (HTTP Requests)
        │
        ▼
FastAPI Backend
        │
        ▼
PostgreSQL Database

---

# Architecture Layers

## 1. Presentation Layer

Technology:
- React.js

Responsibilities:

- Display user interface
- Collect user input
- Send API requests
- Display API responses

Examples:

- Login Page
- Home Page
- Product Page
- Cart
- Checkout
- Seller Dashboard
- Admin Dashboard

---

## 2. Application Layer

Technology:

- FastAPI

Responsibilities:

- Business logic
- Authentication
- Authorization
- Product management
- Order management
- Payment processing
- Validation
- API development

---

## 3. Data Layer

Technology:

- PostgreSQL

Responsibilities:

- Store users
- Store sellers
- Store products
- Store orders
- Store payments
- Store reviews

---

# Request Flow

Example:

Customer searches for "Mango Pickle"

React Frontend
        │
        ▼
GET /products?search=mango
        │
        ▼
FastAPI
        │
        ▼
Search PostgreSQL
        │
        ▼
Return Matching Products
        │
        ▼
React displays products

---

# Authentication Flow

Customer Login

React
        │
        ▼
POST /login
        │
        ▼
FastAPI
        │
Verify Email & Password
        │
        ▼
Generate JWT Token
        │
        ▼
Return Token
        │
        ▼
React Stores Token
        │
        ▼
Customer Dashboard

---

# Technologies Used

Frontend
- React.js

Backend
- FastAPI

Database
- PostgreSQL

Authentication
- JWT

API Testing
- Postman

Version Control
- Git

Repository Hosting
- GitHub

Code Editor
- Visual Studio Code

Deployment (Future)
- Docker
- AWS

---

# Benefits of This Architecture

- Easy to maintain
- Scalable
- Secure
- Fast
- Easy to test
- Modular
- Suitable for real-world applications