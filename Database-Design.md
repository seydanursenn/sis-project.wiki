I used PostgreSQL to store student records.

The students table contains five fields:

| Field | Data Type |
|---|---|
| id | VARCHAR(20) |
| name | VARCHAR(100) |
| surname | VARCHAR(100) |
| department | VARCHAR(150) |
| email | VARCHAR(255) |

The student ID is the primary key, and the email address must be unique. All fields are required.

I created database/init.sql to initialize the table automatically when the system starts.

I also tested database transactions to make sure that failed operations do not leave incomplete changes.