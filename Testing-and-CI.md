At first, I tested the application features separately while developing them.

Later, I noticed that some CRUD tests depended on student records created by previous tests. I solved this by creating a shared test setup and a separate PostgreSQL test database.

I integrated the tests with CMake and CTest.

The project now has nine automated test groups, including 41 individual validation checks.

All nine test groups passed during local testing.

I also configured GitHub Actions to build the application, run the tests, check the Bash scripts, and build the Docker image. The CI workflow completed successfully.