# 🚖 Ola Ride Cancellation Analysis

### 📊 Project Overview
Analyzed a dataset of **2,0000+ bookings** using **SQL** and **Power BI** to identify cancellation patterns. This project visualizes ride volume, revenue loss, and rating correlations, providing actionable insights to help reduce cancellation rates by **~10%**.

### 🛠️ Tech Stack
* **SQL (MySQL):** Data extraction, transformation, and complex querying.
* **Power BI:** Interactive dashboard creation with 5 distinct views.
* **Excel:** Initial data cleaning and verification.

### 🔍 Key Insights
* **Trends:** Identified peak cancellation hours and high-risk vehicle types (Prime vs. Auto).
* **Root Causes:** Analyzed specific reasons for driver vs. customer cancellations.
* **Revenue Impact:** Quantified daily revenue loss from unfulfilled rides.

### 📝 Sample SQL Query
*Retrieve all successful bookings:*
```sql
SELECT * FROM bookings WHERE Booking_Status = 'Success';
