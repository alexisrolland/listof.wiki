# Users
* Changing the user or role without changing the password would still replace the password with null value, preventing the user to re-login. You can workaround this issue by resetting user's password.

# Restore
* It is not possible to restore lists of values which have a circular reference on themselves (meaning they contain a relationship / foreign key pointing to themselves). This goes against the referential integrity constraints defined in the table when inserting backup data.