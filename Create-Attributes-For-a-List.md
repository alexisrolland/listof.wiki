In the **Edit List** page, click on the **Add Attribute** button.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_1.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_1.png?raw=true)

Give it a **Name** and a **Data Type**. It is recommended to have names in singular form and title case, ex: **Is Destroyed**. Note the data type cannot be changed once the attribute is created.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_2.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_2.png?raw=true)

Other properties of the attribute are optional:
<table>
  <tr>
    <th>Property</th><th>Description</th>
  </tr>
  <tr>
    <td>Description</td><td>Description of the attribute.</td>
  </tr>
  <tr>
    <td>Mandatory</td><td>Make this attribute mandatory when creating records in the list. This property cannot be changed once the attribute is created.</td>
  </tr>
  <tr>
    <td>Unique</td><td>Values in the attribute must be unique for the list. This property cannot be changed once the attribute is created.</td>
  </tr>
  <tr>
    <td>Link with List</td><td>Configure this attribute to use values coming from another list. This will make the attribute a foreign key of the selected list table. This property cannot be changed once the attribute is created.</td>
  </tr>
<tr>
    <td>Default Value</td><td>Default value to use when creating records in the list.</td>
  </tr>
</table>

Creating an attribute automatically creates a new column in the list table. The column name is the attribute name converted to snake case. For instance **Is Destroyed** creates a column **is_destroyed** in table **public.star_wars_planet**.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_3.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_3.png?raw=true)

Once the column is created, queries and mutations are instantly updated in the GraphQL API.

[![Create List](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_4.png)](/alexisrolland/listof/blob/master/doc/user_guide/create_attribute_4.png?raw=true)