Click the **Create List** button from the home page or from the application header.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_list_1.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_list_1.png?raw=true)

Give it a **Name** and a **Description**. It is recommended to have names in singular form and title case, ex: **Star Wars Planet**. Select a **User Group**, this will determine which users can see your list. **Public** user group means all users including anonymous users will see the list.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_list_2.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_list_2.png?raw=true)

Creating a list automatically creates a new table in ListOf database **public** schema. The table name is the list name converted to snake case. For instance **Star Wars Planet** creates a table **public.star_wars_planet**.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_list_3.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_list_3.png?raw=true)

The following columns are automatically created in the list table:
<table>
  <tr>
    <th>Column</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the record in the list, used as a primary key.</td>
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
  <tr>
    <td>user_group_id</td><td>Integer</td><td>Foreign key of the user_group table, to indicate to which user group the record belongs to. This is defaulted to the list user group.</td>
  </tr>
</table>

Once the table is created, queries and mutations are instantly generated in the GraphQL API.

[![GraphQL Queries And Mutations](/alexisrolland/listof/blob/master/doc/user_guide/create_list_4.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_list_4.png?raw=true)