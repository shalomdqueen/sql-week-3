# sql-week-3
sql assignment week 3

_ _ Question 1: Create a table named student with the following columns:
-- id (INT, primary key)
CREATE TABLE student (
    id INT PRIMARY KEY,
    fullName VARCHAR(100),
    age INT
);

_ _ Question 2: Insert three records into the student table
INSERT INTO student (id, fullName, age)
VALUES 
    (1, 'Alice Johnson', 20),
    (2, 'Brian Smith', 22),
    (3, 'Catherine Lee', 19);
_ _ Question 3: Select all UPDATE the age of the student with id 2 to 20
    UPDATE student
SET age = 20
WHERE id = 2;


