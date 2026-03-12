Hibernate HQL Ticket Management

This project demonstrates **Hibernate Query Language (HQL)** using a Ticket entity in a Maven Hibernate project.

Database Connection

jdbc:mysql://localhost:3306/fsadexam
username: root
password: root

Steps to Run
1. Create database
CREATE DATABASE fsadexam;
2. Run ClientDemo.java

3. Check output in MySQL
4. 
SELECT * FROM Ticket;

Sample Output

Console Output:

Updated Records = 1

Database Table:

| id | name  | date       | status    |
| -- | ----- | ---------- | --------- |
| 1  | Arjun | 2026-03-12 | Confirmed |

Package
com.klef.fsad.exam
