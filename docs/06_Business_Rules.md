# FoodConnect - Business Rules

## Introduction

This document defines the business rules that govern how FoodConnect operates. These rules ensure consistency, security, and a smooth experience for customers, sellers, and administrators.

---

## Seller Rules

### BR-01
A seller must register before creating a shop.

### BR-02
A seller must be approved by the administrator before publishing products.

### BR-03
A seller can manage only their own products.

### BR-04
A seller cannot accept new orders if their shop is marked as inactive.

### BR-05
A seller cannot sell products that are marked as out of stock.

---

## Customer Rules

### BR-06
A customer must register and log in before placing an order.

### BR-07
A customer can add products only from available sellers.

### BR-08
A customer cannot place an order for out-of-stock products.

### BR-09
A customer can cancel an order only before the seller starts preparing it.

### BR-10
A customer can submit a review only after receiving the order.

---

## Order Rules

### BR-11
Every order must have a unique Order ID.

### BR-12
Every order must belong to one customer.

### BR-13
An order must contain at least one product.

### BR-14
Order status must follow this sequence:

Placed → Confirmed → Preparing → Packed → Out for Delivery → Delivered

---

## Payment Rules

### BR-15
Payment must be completed before an order is confirmed.

### BR-16
Each successful payment generates a payment record.

### BR-17
Failed payments should not create an order.

---

## Product Rules

### BR-18
Every product must belong to a category.

### BR-19
Product price cannot be zero or negative.

### BR-20
Product quantity cannot be negative.

---

## Admin Rules

### BR-21
Only administrators can approve sellers.

### BR-22
Only administrators can block sellers or customers.

### BR-23
Administrators can remove products that violate platform policies.

### BR-24
Administrators can manage product categories.

---

## Platform Rules

### BR-25
Every user must have a unique email address.

### BR-26
Every seller can create only one shop.

### BR-27
The system should record the date and time for important activities such as registration, orders, and payments.

### BR-28
Customers can view only their own orders.

### BR-29
Sellers can view only orders placed in their own shop.

### BR-30
Users must accept the platform's Terms and Conditions before creating an account.