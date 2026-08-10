# FoodConnect - Database Design

## Introduction

This document describes the database structure for the FoodConnect platform.

The database stores information about users, sellers, products, orders, payments, reviews, and other platform activities.

---

# Database Tables

## 1. Users

Purpose:
Stores all registered users.

Main Fields

- user_id (Primary Key)
- full_name
- email
- phone_number
- password
- role (Customer / Seller / Admin)
- created_at

---

## 2. Sellers

Purpose:
Stores seller-specific information.

Main Fields

- seller_id (Primary Key)
- user_id (Foreign Key)
- shop_name
- business_type
- verification_status
- address
- created_at

---

## 3. Shops

Purpose:
Stores shop details.

Main Fields

- shop_id (Primary Key)
- seller_id (Foreign Key)
- shop_name
- description
- shop_logo
- opening_time
- closing_time

---

## 4. Categories

Purpose:
Stores product categories.

Examples:

- Pickles
- Snacks
- Sweets
- Bakery
- Beverages

Main Fields

- category_id
- category_name

---

## 5. Products

Purpose:
Stores all products.

Main Fields

- product_id
- seller_id
- category_id
- product_name
- description
- price
- stock_quantity
- image_url
- availability

---

## 6. Orders

Purpose:
Stores customer orders.

Main Fields

- order_id
- customer_id
- total_amount
- payment_status
- order_status
- order_date

---

## 7. Order Items

Purpose:
Stores products inside each order.

Main Fields

- order_item_id
- order_id
- product_id
- quantity
- price

---

## 8. Payments

Purpose:
Stores payment details.

Main Fields

- payment_id
- order_id
- payment_method
- payment_status
- transaction_id
- payment_date

---

## 9. Reviews

Purpose:
Stores customer reviews.

Main Fields

- review_id
- customer_id
- product_id
- rating
- review
- created_at

---

## 10. Wishlist

Purpose:
Stores customer favourite products.

Main Fields

- wishlist_id
- customer_id
- product_id

---

## 11. Addresses

Purpose:
Stores delivery addresses.

Main Fields

- address_id
- customer_id
- house_number
- street
- city
- state
- pincode

---

## 12. Notifications

Purpose:
Stores notifications.

Main Fields

- notification_id
- user_id
- title
- message
- is_read
- created_at