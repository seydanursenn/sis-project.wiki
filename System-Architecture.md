I divided the application into separate components instead of keeping everything in main.cpp.

- Student: Represents student information.
- Database: Manages the PostgreSQL connection.
- StudentRepository: Handles database operations.
- Validator: Checks user input.
- Logger: Records application events.
- Main: Handles the menu and user interaction.

The application and PostgreSQL run in separate Docker containers. They communicate through the sis-network network.

I used two Docker volumes to preserve student records and application logs.