# User
The `user` table stores authentication information of the users. It is also used to automate database roles management in PostgreSQL. When a user is created in the `user` table, the following operations are triggered:
* A new user `user_<id>` is created in the `pg_roles` table.
* Selected role (`standard`, `advanced`, `admin`) is granted to the new user `user_<id>`.
* Default Public user group `user_group_0` is granted to the new user `user_<id>`.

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
    <td>role</td><td>Text</td><td>Role of the user as defined in [roles & permissions](https://github.com/alexisrolland/listof/wiki/Roles-and-Permissions).</td>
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



# User Group
User groups define a set of users who can access a common set of Lists of values. The user group concept is used to manage row level security on the data which means users can only see the Lists which belong to their groups. When a user group is created in the `user_group` table, a new user group role `user_group_<id>` is created in the `pg_roles` table.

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



# User Group User
The table `user_group_user` is used to manage the assignment of users to user groups. When a user is associated to a user group in the `user_group_user` table, the user group role `user_group_<id>` is automatically granted to the `user_<id>` role in the `pg_roles` table.

**Table:** `user_group`<br/>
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