# Work In Progress
# Roles
Roles and permissions are managed using the internal PostgreSQL role concepts. ListOf uses two roles which define to which database objects users can access to (object-level security).

## Standard
The `standard` role is the default role for all users who wish to manage values of a List. It grants permissions to read, write and delete records on the dedicated tables created for each List.

## Advanced
The `advanced` role is the role used for all users who wish to create and manage Lists. In addition to the permissions of the `standard` role, it grants permissions to create, update and delete Lists as well as their Attributes.

## Admin
The `admin` role is used to manage application users and configuration. It grants the same permissions as the `advanced` role, plus the permissions to read, write and delete the following objects:
* Data types
* Users
* User groups



# Row Level Security
In addition to roles and permissions, ListOf also implements PostgreSQL row-level security. It is used to manage visibility rules on the data so that users only see the data of the groups they belong to. Row-level security is implemented for the following objects:
* Lists
* Attributes