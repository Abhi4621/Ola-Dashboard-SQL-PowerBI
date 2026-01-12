# 🚖 Ola Ride Cancellation Analysis & Dashboard

### 📊 Project Overview
This project analyzes a dataset of **2,0000+ Ola bookings** to understand ride volume trends, booking cancellations, and revenue loss. By utilizing **SQL** for data manipulation and **Power BI** for visualization, I identified key reasons for ride cancellations and developed a dashboard to assist stakeholders in reducing cancellation rates by approximately **10%**.

### 🛠️ Tech Stack
* **Database:** MySQL / SQL Server (Data extraction & Complex Queries)
* **Visualization:** Microsoft Power BI (Interactive Dashboard)
* **Data Processing:** Microsoft Excel (Initial cleaning & Verification)

### 🔍 Key Insights & Problem Statements Solved
The analysis focuses on answering critical business questions:
1.  **Cancellation Trends:** Which vehicle types (Prime, Mini, Auto) have the highest hourly cancellation rates?
2.  **Reason Analysis:** What are the top reasons for drivers vs. customers cancelling rides?
3.  **Revenue Impact:** How much revenue is lost due to unfulfilled bookings?
4.  **Customer/Driver Ratings:** Is there a correlation between lower ratings and cancellation frequency?

### 📈 Dashboard Features
The Power BI dashboard includes 5 distinct views:
* **Overall Performance:** Total bookings, success rates, and revenue snapshots.
* **Vehicle Type Analysis:** Breakdown of ride volume by car category.
* **Revenue Trends:** Daily and weekly revenue patterns.
* **Cancellation Analysis:** Heatmaps showing cancellation reasons vs. time of day.
* **Ratings View:** Distribution of driver and customer feedback.

### 📝 SQL Queries (Sample)
*Below are a few examples of the business questions answered using SQL:*
- *Retrieve all successful bookings:*
  ```sql
  SELECT * FROM bookings WHERE Booking_Status = 'Success';
  Find the average ride distance for each vehicle type:

SQL

SELECT Vehicle_Type, AVG(Ride_Distance) as Avg_Distance FROM bookings GROUP BY Vehicle_Type;
List the top 5 customers who booked the highest number of rides:

SQL

SELECT Customer_ID, COUNT(Booking_ID) as Total_Rides FROM bookings GROUP BY Customer_ID ORDER BY Total_Rides DESC LIMIT 5;
📂 Project Structure
Data/ - Raw dataset (CSV/Excel) containing 2,000 booking records.

SQL_Scripts/ - .sql files containing the 10+ problem statements and solutions.

PowerBI/ - The .pbix file containing the interactive dashboard.

Screenshots/ - Images of the dashboard and key SQL outputs.

Created by Abhi Pandey
