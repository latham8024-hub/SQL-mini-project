# **E-Learning Platform Purchase Analysis Using MySQL**

**Project Summary Report**

### **1\. Introduction**

The objective of this project is to analyze an E-Learning Platform's purchase data using MySQL. The platform offers various online courses to learners across different countries. The analysis focuses on understanding sales performance, learner purchasing behavior, and popular course categories to support better business decisions.

### **2\. Database Design**

A relational database named `elearning` was created using MySQL with three tables:

* **Learners:** Stores learner information, including learner ID, full name, and country.  
* **Courses:** Stores course details, including course ID, course name, category, and unit price.  
* **Purchases:** Stores purchase transactions, including purchase ID, learner ID, course ID, quantity, and purchase date.

Primary keys and foreign keys were implemented to maintain data integrity and establish relationships between the tables.

### **3\. SQL Techniques Used**

The project applied the following SQL concepts:

* **Database Creation and Data Entry:** CREATE DATABASE, CREATE TABLE, INSERT INTO.  
* **Joins:** INNER JOIN, LEFT JOIN, and RIGHT JOIN to combine data from multiple tables.  
* **Aggregation:** SUM(), COUNT(), AVG(), GROUP BY, and HAVING to analyze sales and learner activity.  
* **Subqueries:** Used to identify learners spending above average, compare course prices, and analyze country-wise spending.  
* **CTE:** Used to calculate total spending per learner.  
* **CASE Expression:** Classified learners into High Value, Medium Value, and Low Value categories based on their spending.  
* **NULL Handling:** Used IFNULL() and COALESCE() to replace missing purchase counts with zero.  
* **Views:** Created `category_performance_view` to summarize category-wise sales performance.

### **4\. Key Business Insights**

The analysis helps management identify:

* Learners who contribute the highest revenue.  
* The most popular courses based on purchase quantity.  
* Course categories generating the highest revenue.  
* Learners purchasing courses from multiple categories.  
* Courses that have not received any purchases.  
* Learners whose spending is higher than the average spending overall and within their country.

### **5\. Business Recommendations**

Based on the analysis, the following recommendations are suggested:

1. **Focus on Popular Courses:** Increase marketing efforts for courses with the highest purchase quantities.  
2. **Improve Course Promotion:** Introduce discounts and promotional campaigns for courses with low or zero purchases.  
3. **Retain High-Value Learners:** Provide loyalty rewards, special offers, and exclusive course bundles to high-spending learners.  
4. **Expand Successful Categories:** Invest in categories that generate higher revenue and attract more learners.  
5. **Targeted Marketing:** Develop country-specific marketing strategies based on learner spending behavior.

### **6\. Conclusion**

This project demonstrates how MySQL can be used to manage, analyze, and interpret e-learning purchase data. By applying joins, aggregate functions, subqueries, CTEs, CASE expressions, NULL handling, and views, meaningful business insights can be generated. These insights can help management improve course sales, understand learner behavior, and make data-driven business decisions.

**Tools Used:** MySQL and MySQL Workbench.

