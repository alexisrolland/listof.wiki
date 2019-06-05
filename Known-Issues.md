# Users
* Changing the user or role without changing the password would still replace the password with null value, preventing the user to re-login.

# Upload CSV
* Empty lines in the CSV file would create empty records in the list if none of the columns is required.