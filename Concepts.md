# Data Model
![Data Model](https://github.com/alexisrolland/listof/blob/master/doc/data_model.png)

## Concepts
- [Lists](#lists)
- [Attributes](#attributes)
- [Data types](#data-types)
- [Database triggers](#database-triggers)



# Lists
Lists are entities for which you want to manage values. When creating a list, a new **table** is automatically created in the database under the `public` schema.

## Table: `sys_list`
<table>
  <tr>
    <th>Attribute</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the list, used as a primary key.</td>
  </tr>
  <tr>
    <td>name</td><td>Text</td><td>Name of the list, must be unique.</td>
  </tr>
  <tr>
    <td>description</td><td>Text</td><td>Description of the list.</td>
  </tr>
  <tr>
    <td>table_name</td><td>Text</td><td>Name used to create the actual table which contains values for this list. It is generated based on the name column but spaces are replaced by underscore (_) and text is lower cased. </td>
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
    <td>user_group_id</td><td>Integer</td><td>Foreign key of the user_group table, to indicate to which user group the record belongs to.</td>
  </tr>
</table>

## Database Triggers
- `list_create_list_table`: Create a new table in the `public` schema when a new list is created in the `sys_list` table.
- `list_delete_list_table`: Drop the corresponding table from the `public` schema when a list is deleted from the `sys_list` table.
- `list_rename_list_table`: Rename the corresponding table in the `public` schema when the name of a list is updated in the `sys_list` table.




# Attributes
Attributes describe the values of a list. When creating an attribute, a new **column** is automatically created in the corresponding list table.

## Table: `sys_attribute`
<table>
  <tr>
    <th>Attribute</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the attribute, used as a primary key.</td>
  </tr>
  <tr>
    <td>name</td><td>Text</td><td>Name of the attribute, must be unique.</td>
  </tr>
  <tr>
    <td>description</td><td>Text</td><td>Description of the attribute.</td>
  </tr>
  <tr>
    <td>column_name</td><td>Text</td><td>Name used to create the actual table column which contains values for this attribute. It is generated based on the name column but spaces are replaced by underscore (_) and text is lower cased. </td>
  </tr>
  <tr>
    <td>flag_unique</td><td>Boolean</td><td>Flag to indicate if values stored in this attribute should be unique in the list.</td>
  </tr>
  <tr>
    <td>flag_mandatory</td><td>Boolean</td><td>Flag to indicate if attribute is mandatory when creating a new value in the list.</td>
  </tr>
  <tr>
    <td>default_value</td><td>Text</td><td>Default value to use for this attribute when creating a new value in the list.</td>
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
    <td>user_group_id</td><td>Integer</td><td>Foreign key of the user_group table, to indicate to which user group the record belongs to.</td>
  </tr>
  <tr>
    <td>list_id</td><td>Integer</td><td>Foreign key of the sys_list table, to indicate to which list the attribute belongs to.</td>
  </tr>
  <tr>
    <td>data_type_id</td><td>Integer</td><td>Foreign key of the sys_data_type table, to indicate which data type should be the column created in the list table.</td>
  </tr>
  <tr>
    <td>linked_attribute_id</td><td>Integer</td><td>Foreign key of the sys_attribute table, when attribute is a link to another list of values, this column is used to indicate which attribute of the linked list should be used to select the value.</td>
  </tr>
</table>

## Database Triggers
- `attribute_create_list_column`: Create a new column on the list table in the `public` schema when a new attribute is created in the `sys_attribute` table.
- `attribute_delete_list_column`: Drop the corresponding column from the list table in the `public` schema when an attribute is deleted from the `sys_attribute` table.
- `attribute_rename_list_column`: Rename the corresponding column in the list table in the `public` schema when the name of an attribute is updated in the `sys_attribute` table.






# Data Types
Data types are used to specify which type should be the attribute of a list, such as `text`, `integer`, `boolean`, etc... Data types values are the ones supported by PostgreSQL database.

**Table:** `sys_data_type`<br/>
<table>
  <tr>
    <th>Attribute</th><th>Type</th><th>Description</th>
  </tr>
  <tr>
    <td>id</td><td>Integer</td><td>Unique identifier of the data type, used as a primary key.</td>
  </tr>
  <tr>
    <td>name</td><td>Text</td><td>Name of the data type according to the data types supported in PostgreSQL.</td>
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
    <td>user_group_id</td><td>Integer</td><td>Foreign key of the user_group table, to indicate to which user group the record belongs to.</td>
  </tr>
</table>

**List of Data Types**
<table>
  <tr>
    <th>id</th><th>name</th>
  </tr>
  <tr>
    <td>1</td><td>bigint</td>
  </tr>
  <tr>
    <td>2</td><td>boolean</td>
  </tr>
  <tr>
    <td>3</td><td>char</td>
  </tr>
  <tr>
    <td>4</td><td>date</td>
  </tr>
  <tr>
    <td>5</td><td>decimal</td>
  </tr>
  <tr>
    <td>6</td><td>integer</td>
  </tr>
  <tr>
    <td>7</td><td>real</td>
  </tr>
  <tr>
    <td>8</td><td>smallint</td>
  </tr>
  <tr>
    <td>9</td><td>text</td>
  </tr>
  <tr>
    <td>10</td><td>timestamp</td>
  </tr>
  <tr>
    <td>11</td><td>varchar</td>
  </tr>
</table>