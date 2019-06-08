# Data Model
- [Users](#users)
- [User Groups](#user-groups)
- [User Group Membership](#user-group-membership)

![Users](https://github.com/alexisrolland/listof/blob/master/doc/users.png)

# Users
The `user` table stores authentication information of the users. It is also used to automate database roles management in PostgreSQL. When a user is created in the `user` table, the following operations are triggered:
* A new user `user_<id>` is created in the `pg_roles` table.
* The selected `role` is granted to the new user `user_<id>` in the `pg_roles` table.
* The default `Public` user group `user_group_0` is granted to the new user `user_<id>` in the `pg_roles` table.

## Table: `user`
<table>
  <tr>
    <th>Attribute</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the user, used as a primary key.</td>
  </tr>
  <tr>
    <td>email</td><td>Text</td><td>E-mail of the user, must be unique.</td>
  </tr>
  <tr>
    <td>password</td><td>Text</td><td>Encrypted password of the user.</td>
  </tr>
  <tr>
    <td>role</td><td>Text</td><td>Role of the user as defined in roles & permissions page (standard, advanced, admin).</td>
  </tr>
  <tr>
    <td>flag_active</td><td>Boolean</td><td>Boolean value to indicate if the user is active or inactive. Inactive users cannot login to ListOf (WIP).</td>
  </tr>
  <tr>
    <td>created_date</td><td>Timestamp</td><td>Record created date.</td>
  </tr>
  <tr>
    <td>updated_date</td><td>Timestamp</td><td>Record last updated date.</td>
  </tr>
  <tr>
    <td>created_by_id</td><td>Integer</td><td>Foreign key of the user table, to indicate which user created the record.</td>
  </tr>
  <tr>
    <td>updated_by_id</td><td>Integer</td><td>Foreign key of the user table, to indicate which user updated the record.</td>
  </tr>
</table>



# User Groups
User groups define a set of users who can access a common scope of lists. User groups are used to manage row level security on the data, which means users can only see the lists which belong to their user groups. When a user group is created in the `user_group` table, a new user group `user_group_<id>` is created in the `pg_roles` table.

## Table: `user_group`
<table>
  <tr>
    <th>Attribute</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the user, used as a primary key.</td>
  </tr>
  <tr>
    <td>name</td><td>Text</td><td>Name of the user group, must be unique.</td>
  </tr>
  <tr>
    <td>created_date</td><td>Timestamp</td><td>Record created date.</td>
  </tr>
  <tr>
    <td>updated_date</td><td>Timestamp</td><td>Record last updated date.</td>
  </tr>
  <tr>
    <td>created_by_id</td><td>Integer</td><td>Foreign key of the user table, to indicate which user created the record.</td>
  </tr>
  <tr>
    <td>updated_by_id</td><td>Integer</td><td>Foreign key of the user table, to indicate which user updated the record.</td>
  </tr>
</table>



# User Group Membership
The table `user_group_membership` is used to manage the membership of users to user groups. When a user is linked to a user group in the `user_group_membership` table, the user group `user_group_<id>` is automatically granted to the user `user_<id>` in the `pg_roles` table.

## Table: `user_group_user`
<table>
  <tr>
    <th>Attribute</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the user, used as a primary key.</td>
  </tr>
  <tr>
    <td>created_date</td><td>Timestamp</td><td>Record created date.</td>
  </tr>
  <tr>
    <td>created_by_id</td><td>Integer</td><td>Foreign key of the user table, to indicate which user created the record.</td>
  </tr>
  <tr>
    <td>user_group_id</td><td>Integer</td><td>Foreign key of the user_group table, to indicate to which user group the user belongs to.</td>
  </tr>
  <tr>
    <td>user_id</td><td>Integer</td><td>Foreign key of the user table, to indicate to which user is assigned to the user group.</td>
  </tr>
</table>