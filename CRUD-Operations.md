After establishing the database connection, I implemented the CRUD operations in StudentRepository.cpp.

The application supports:

- Adding new students.
- Listing all students.
- Searching by student ID.
- Updating existing student information.
- Deleting students after confirmation.

I used parameterized SQL queries instead of directly combining user input with SQL statements.

During testing, I checked duplicate records, missing student IDs, and failed updates. I also verified that the original student information was preserved when an update failed because of a duplicate email address.