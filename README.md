# SQL-mini-project
USE elearning;

-- to create the table
CREATE TABLE learners (
learner_id INT PRIMARY KEY,
learner_name VARCHAR(100) NOT NULL,
country VARCHAR(50),
email VARCHAR (100) UNIQUE,
registration_date DATE
);

CREATE TABLE categories (
category_id INT PRIMARY KEY,
category_name VARCHAR(100) NOT NULL UNIQUE
);


CREATE TABLE courses (
course_id INT PRIMARY KEY,
course_name VARCHAR(100) NOT NULL,
category_id INT,
unit_price DECIMAL(10,2),
FOREIGN KEY (category_id) REFERENCES categories (category_id)
);

CREATE TABLE purchases (
purchase_id INT PRIMARY KEY,
learner_id INT,
course_id INT,
quantity INT,
purchase_date DATE,
amount DECIMAL(10,2),
FOREIGN KEY (learner_id) REFERENCES learners (learner_id),
FOREIGN KEY (course_id) REFERENCES courses (course_id)
);

ALTER TABLE purchases 
DROP COLUMN quantity;

--insert sample data
USE elearning;
INSERT INTO learners VALUES
(1, 'Arun', 'India', 'arun@gmail.com', '2025-01-10'),
(2, 'Priya', 'USA', 'priya@gmail.com', '2025-02-15'),
(3, 'Rahul', 'India', 'rahul@gmail.com', '2025-03-20'),
(4, 'Sneha', 'UK', 'sneha@gmail.com', '2025-04-05'),
(5, 'David', 'Canada', 'david@gmail.com', '2025-05-12'),
(6, 'Anjali', 'India', 'anjali@gmail.com', '2025-06-18'),
(7, 'John', 'USA', 'john@gmail.com', '2025-07-22'),
(8, 'Meena', 'Australia', 'meena@gmail.com', '2025-08-10');

INSERT INTO categories VALUES
(1, 'Programming'),
(2, 'Data Science'),
(3, 'Business'),
(4, 'Design'),
(5, 'Marketing');

INSERT INTO courses VALUES
(101, 'Python for Beginners', 1, 2999),
(102, 'Java Programming', 1, 3499),
(103, 'Data Analytics', 2, 3999),
(104, 'Machine Learning', 2, 4999),
(105, 'Business Management', 3, 2499),
(106, 'Graphic Design', 4, 1999),
(107, 'Digital Marketing', 5, 2999),
(108, 'Advanced SQL', 2, 3499);

INSERT INTO purchases VALUES
(1, 1, 101, '2025-01-15', 2999),
(2, 2, 103, '2025-02-20', 3999),
(3, 3, 102, '2025-03-25', 3499),
(4, 1, 104, '2025-04-10', 4999),
(5, 4, 106, '2025-04-15', 1999),
(6, 5, 105, '2025-05-20', 2499),
(7, 6, 103, '2025-06-12', 3999),
(8, 2, 107, '2025-06-18', 2999),
(9, 7, 108, '2025-07-05', 3499),
(10, 8, 101, '2025-07-15', 2999),
(11, 3, 104, '2025-08-10', 4999),
(12, 1, 103, '2025-08-20', 3999),
(13, 4, 107, '2025-09-05', 2999),
(14, 6, 102, '2025-09-15', 3499),
(15, 5, 108, '2025-10-10', 3499);

--DATA EXPLORATION USING QUERIES

DISPLAY ALL LEARNERS

SELECT * FROM learners;

DISPLAY ALL AVAILABLE COURSES

SELECT * FROM courses;

USE elearning;
SELECT 
c.course_id,
c.course_name,
cat.category_name,
c.unit_price
FROM courses c
JOIN categories cat
ON c.category_id = cat.category_id;


USE elearning;
SELECT 
c.course_id AS Course_ID,
c.course_name AS Course_Name,
ROUND(SUM(p.amount),2) AS Total_Amount
FROM courses c
JOIN purchases p
ON c.course_id, p.course_id
GROUP BY c.course_id, c.course_name
ORDER BY Total_Amount DESC;

SELECT
l.learner_id AS Learner_ID,
l.learner_name AS Learner_Name,
l.country AS Country,
ROUND(SUM(p.amount),2) AS Total_Spending
FROM learners l
JOIN purchases p
  ON l.learner_id = p.learner_id
GROUP BY l.learner_id, l.learner_name, l.country
ORDER BY Total_Spending DESC;

USE elearning;  
SELECT
c.course_id AS Course_ID,
c.course_name AS Course_Name,
COUNT(P.purchase_id) AS Total_Quantity
FROM courses c
JOIN purchases p
  ON c.course_id = p.course_id
GROUP BY c.course_id, c.course_name 
ORDER BY Total_Quantity DESC; 
  
SELECT
cat.category_id AS Category_ID,
cat.category_name AS Category_Name,
ROUND(SUM(p.amount), 2) AS Total_Revenue,
COUNT(DISTINCT p.learner_id) AS Unique_Learners
FROM categories cat
JOIN courses c
  ON cat.category_id = c.category_id
JOIN purchases p
  ON c.course_id = p.course_id
GROUP BY cat.category_id, cat.category_name
ORDER BY Total_Revenue DESC;

SELECT
l.learner_id AS Learner_ID,
l.learner_name AS Learner_Name,
COUNT(DISTINCT cat.category_id) AS Total_Categories
FROM learners l
JOIN purchases p
    ON l.learner_id = P.learner_id
JOIN courses c
    ON  p.course_id = c.course_id
JOIN categories cat
    ON  c.category_id = cat.category_id
GROUP BY l.learner_id, l.learner_name
ORDER BY Total_Categories DESC;
   
SELECT
c.course_id AS Course_ID,
c.course_name AS Course_Name,
c.unit_price AS Unit_Price
FROM courses c
LEFT JOIN purchases p
    ON c.course_id = p.course_id
WHERE p.purchase_id IS NULL;   
 
SELECT
l.learner_id AS Learner_ID,
l.learner_name AS Learner_Name,
ROUND(SUM(p.amount), 2) AS Total_Spending
FROM learners l
JOIN purchases p
    ON l.learner_id = p.learner_id
GROUP BY
l.learner_id,
l.learner_name
HAVING SUM(p.amount) > (
SELECT AVG(learner_total)
FROM (
SELECT SUM(amount) AS learner_total
FROM purchases
GROUP BY learner_id ) AS avg_spending
)
ORDER BY Total_Spending DESC;

USE elearning;

SELECT
c.course_id AS Course_ID,
c.course_name AS Course_Name,
c.unit_price AS Course_Price
FROM courses c
WHERE c.unit_price > ANY (
SELECT c2.unit_price
FROM courses c2
JOIN categories cat
  ON c2.category_id = cat.category_id
WHERE cat.category_name = 'Beginner'
)
ORDER BY Course_Price DESC;


SELECT
l.learner_id AS Learner_ID,
l.learner_name AS Learner_Name,
l.country AS Country,
ROUND(SUM(p.amount), 2) AS Total_Spending
FROM learners l
JOIN purchases p
ON l.learner_id = p.learner_id
GROUP BY
l.learner_id,
l.learner_name,
l.country
HAVING SUM(p.amount) > (
SELECT AVG(learner_total)
FROM (
SELECT
l2.learner_id,
SUM(p2.amount) AS learner_total
FROM learners l2
JOIN purchases p2
  ON l2.learner_id = p2.learner_id
WHERE l2.country = l.country
GROUP BY l2.learner_id ) AS country_average
)
ORDER BY l.country, Total_Spending DESC;

USE elearning;

WITH Learner_Spending AS (
SELECT
l.learner_id,
l.learner_name,
l.country,
SUM(p.amount) AS total_spending
FROM learners l
JOIN purchases p
	ON l.learner_id = p.learner_id
GROUP BY l.learner_id, l.learner_name, l.country
)
SELECT
learner_id AS Learner_ID,
learner_name AS Learner_Name,
country AS Country,
ROUND(total_spending, 2) AS Total_Spending
FROM Learner_Spending
WHERE total_spending > 10000
ORDER BY Total_Spending DESC;

SELECT
l.learner_id AS Learner_ID,
l.learner_name AS Learner_Name,
ROUND(SUM(p.amount), 2) AS Total_Spending,
CASE
WHEN SUM(p.amount) > 15000 THEN 'High Value'
WHEN SUM(p.amount) BETWEEN 8000 AND 15000 THEN 'Medium Value'
WHEN SUM(p.amount) < 8000 THEN 'Low Value'
END AS Learner_Category
FROM learners l
JOIN purchases p
    ON l.learner_id = p.learner_id
GROUP BY l.learner_id, l.learner_name
ORDER BY Total_Spending DESC;


CREATE VIEW category_performance_view AS
SELECT
cat.category_name AS Category,
    SUM(p.amount) AS Total_Revenue,
    COUNT(p.purchase_id) AS Number_of_Purchases,
    ROUND(AVG(p.amount), 2) AS Average_Revenue_Per_Purchase
FROM categories cat
JOIN courses c
ON cat.category_id = c.category_id
JOIN purchases p
ON c.course_id = p.course_id
GROUP BY
cat.category_id,
cat.category_name;

SELECT * FROM category_performance_view;
