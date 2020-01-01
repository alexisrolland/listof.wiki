Data created in ListOf can be accessed in two ways:
* Directly from ListOf database using an ODBC or JDBC connection
* Over http from the GraphQL API

# Using Python via ODBC
Here is an example how to connect to ListOf database in Python via ODBC. It requires the package [pyodbc](https://github.com/mkleehammer/pyodbc).
```python
import pyodbc

# Set connection string
login = 'postgres'
password = 'change_me'
connection_string = 'driver={PostgreSQL Unicode};server=10.0.75.0;port=5432;database=listof;'
connection_string = f'{connection_string}uid={login};'
connection_string = connection_string = f'{connection_string}pwd={password};'

# Connect to database
connection = pyodbc.connect(connection_string)
connection.setdecoding(pyodbc.SQL_WCHAR, encoding='utf-8')
connection.setencoding(encoding='utf-8')

# Execute dummy query for testing
cursor = connection.cursor()
cursor.execute("select 'Hello World';")
row = cursor.fetchone()
print(row)
```