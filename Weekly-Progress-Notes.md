These notes summarize my development progress based on the three project stages. I prepared them retrospectively using my commits, issues, and pull requests.

## Week 1 - Project Setup and Database

- Set up WSL Ubuntu and Docker Desktop.
- Created the GitHub repository and project structure.
- Developed the basic CLI menu and student model.
- Prepared the PostgreSQL database schema.
- Implemented and tested the database connection.

One of the difficulties I encountered was getting the development environment and database library to work correctly.

## Week 2 - Application Development

- Implemented all student CRUD operations.
- Added input validation and Turkish character support.
- Implemented error handling and logging.
- Prepared the Dockerfile and Bash scripts.
- Tested database transactions and persistent storage.

I encountered disk space and library compatibility problems during development. Moving Docker storage and using Ubuntu 24.04 inside the application container helped me continue.

## Week 3 - Testing and Final Preparation

- Improved the existing unit and integration tests.
- Integrated CMake and CTest.
- Successfully passed all nine automated test groups.
- Configured GitHub Actions.
- Published the application image on Docker Hub.
- Prepared README.md, INSTALL.md, MANUAL.md, and the Wiki.
- Organized the project board and milestones.

The application is working. The remaining tasks are the final release, submission checks, and presentation preparation.