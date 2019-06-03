1. In the **Edit list** page, click on the **Add Attribute** button.
2. Give it a **Name** and a **Data Type**. It is recommended to have names in singular form and title case, ex: Name. Note the data type cannot be changed once the attribute is created.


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
    <td>Link with List</td><td>This attribute should be filled with values coming from another list.</td>
  </tr>
  <tr>
    <td>updated_by_id</td><td>Integer</td><td>Foreign key of the user table, to indicate which user updated the record.</td>
  </tr>
  <tr>
    <td>user_group_id</td><td>Integer</td><td>Foreign key of the user_group table, to indicate to which user group the record belongs to. This is defaulted to the list user group.</td>
  </tr>
</table>