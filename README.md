# Air Cargo Analysis (SQL Project)

## Overview
This project analyzes airline passenger, ticket, and route data using SQL to improve customer experience and operational efficiency. It focuses on customer travel patterns, ticket sales, revenue analysis, and flight route optimization through relational database techniques.

---

## Problem Statement
Air Cargo aims to improve customer satisfaction and optimize airline operations by analyzing passenger travel records, ticket purchases, and flight routes. This project uses SQL to generate business insights that support customer management and operational decision-making.

---

## Objectives
- Analyze passenger travel records
- Identify regular customers
- Calculate ticket sales revenue
- Evaluate business class performance
- Analyze flight routes
- Improve query performance using indexing
- Implement views and stored procedures

---

## Database Structure

### customer
Contains customer information including customer ID, name, date of birth, and gender.

### passengers_on_flights
Contains passenger travel details including aircraft, routes, class, flight number, and travel date.

### ticket_details
Contains ticket purchase details including airline brand, ticket price, number of tickets, and aircraft.

### routes
Contains flight route information including origin, destination, aircraft, and travel distance.

---

## Key SQL Concepts Used
- Database and Table Creation
- Data Import (CSV)
- SELECT Queries
- JOINs
- Subqueries
- Aggregate Functions
- GROUP BY
- Window Functions
- Views
- Stored Procedures
- Indexing
- Execution Plan Analysis
- ROLLUP

---

## Key Tasks Performed
- Imported airline datasets into MySQL
- Designed an ER diagram
- Retrieved passenger travel information
- Calculated business class revenue
- Combined customer and ticket information
- Identified Economy Plus passengers
- Used window functions to determine maximum ticket prices
- Optimized queries using indexes
- Examined execution plans
- Calculated ticket revenue using ROLLUP
- Created business class views
- Developed stored procedures for route analysis
- Generated customer-wise ticket purchase summaries
- Calculated average passengers per flight route

---

## Key Insights
- The analysis covers 50 customers, with an average of 1.56 passengers per customer, providing an overview of customer booking patterns and passenger distribution.
- The airline offers four travel classes: Business, Economy, Economy Plus, and First Class. The maximum ticket prices vary across these classes, with Business Class recording the highest ticket price of 510, followed by First Class at 395, Economy Plus at 295, and Economy at 190.
- Business Class generates the highest revenue of 6,034, with 13 passengers, making it the largest revenue contributor among the four travel classes.
- The airline generates a total ticket revenue of 15,369 across all aircraft, providing an overview of overall revenue performance.
- Comparing revenue and passenger distribution across different travel classes helps identify the contribution of each class to airline revenue and supports better pricing and service-planning decisions.

---

## Technologies Used
- MySQL
- ER Diagram

