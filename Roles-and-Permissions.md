# Roles
Roles and permissions are managed using the internal PostgreSQL roles feature. The following roles define to which database objects users can access to (object-level security).

## Anonymous
The `anonymous` role is the default role used to query the database for non-authenticated users. It grants permissions to read the lists which belong to the Public user group.

## Standard
The `standard` role is the default role for authenticated users who need to manage values of existing lists. It grants permissions to read, write and delete records in lists.

## Advanced
The `advanced` role is the role used for users who need to manage lists definition and data structure. In addition to the permissions of the `standard` role, it grants permissions to create, update and delete lists as well as their attributes.

## Admin
The `admin` role is used to manage application users and configuration. It grants the same permissions as the `advanced` role, plus the permissions to read, write and delete the following objects:
* Users
* User groups
* Data types



# Row Level Security
In addition to object-level security, ListOf also implements PostgreSQL row-level security thanks to user groups. It is used to manage visibility rules on the data so that users only see the lists of the groups they belong to. Row-level security is implemented for the following objects:
* Lists
* Attributes