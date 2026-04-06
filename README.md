# Music-Store-Data-Analysis-SQL-
Music Store Data Analysis (SQL)
Music Store Data Analysis (SQL)
📌 Project Overview

This project involves analyzing a music store database using SQL in MySQL Workbench. The objective is to extract meaningful insights related to customer behavior, sales performance, and music trends using structured queries.

🗄️ Database Description

The dataset represents a digital music store and typically includes tables such as:

Customers – Customer details
Invoices – Purchase transactions
Invoice_Items – Individual items in each invoice
Tracks – Song details
Albums – Album information
Artists – Artist details
Genres – Music categories
Employees – Staff details
🎯 Objectives
Analyze customer purchasing behavior
Identify top-selling tracks, albums, and artists
Determine the most popular music genres
Find high-value customers
Analyze revenue trends and sales performance
🛠️ Tools & Technologies Used
SQL (MySQL Workbench)
Relational Database Concepts
Joins, Aggregations, Subqueries, CTEs
📈 Key SQL Analysis Performed
Retrieve top customers based on total spending
Find the most popular genres by sales
Identify best-selling artists and albums
Calculate total revenue and sales trends
Analyze customer distribution by country
Find employees with highest sales performance
💡 Sample Queries
-- Top 5 customers by total spending
SELECT customer_id, SUM(total) AS total_spent
FROM invoices
GROUP BY customer_id
ORDER BY total_spent DESC
LIMIT 5;
-- Most popular genre
SELECT g.name, COUNT(*) AS total_sales
FROM invoice_items ii
JOIN tracks t ON ii.track_id = t.track_id
JOIN genres g ON t.genre_id = g.genre_id
GROUP BY g.name
ORDER BY total_sales DESC;
📊 Key Insights
Certain genres dominate overall sales
A small group of customers contributes significantly to revenue
Top artists and albums drive major purchases
Sales vary significantly across different countries

