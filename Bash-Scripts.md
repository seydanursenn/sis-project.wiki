I created five Bash scripts to manage the system without having to enter Docker commands manually every time.

| Script | Purpose |
|---|---|
| start.sh | Starts the database and application |
| stop.sh | Stops the system and preserves data |
| reset.sh | Deletes persistent data after confirmation |
| status.sh | Displays system and database status |
| push.sh | Publishes the Docker image |

I tested repeated startup and shutdown to check whether student records and logs were preserved.

I also tested the reset confirmation and database initialization after a reset.

All five scripts passed Bash syntax and ShellCheck checks.