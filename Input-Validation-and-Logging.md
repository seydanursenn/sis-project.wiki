I added input validation to prevent incorrect student information from being saved.

One detail I wanted to support was Turkish characters in student names. I tested names containing Turkish letters, spaces, hyphens, and apostrophes.

The validator also checks student IDs, email formats, empty fields, and maximum field lengths.

For logging, I created a Logger class with three levels: INFO, WARNING, and ERROR.

I tested whether the log file was created correctly and whether all three log levels were recorded.