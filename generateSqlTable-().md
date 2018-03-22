# Description
generateSqlTable () is a function that will automate the creation, possible dropping, and insertion of tables into our database.

## Steps to Use

1.  Require in the file sqlRunTemplate.js
1. Follow the documentation in running it, or use the below example code, which should create a table called computers.  You will have to use [Jordan's Computer JSON](https://github.com/jordan-castelloe/node-exercises/blob/master/bangazon-db/data/json/computers.json) data to test.  This data would be put into the variable computers.
```js
generateSqlTable(
  {
    tableName: `computers`,
    columns: 
      `computer_id INTEGER PRIMARY KEY,
      purchase_date TEXT,
      decommission_date TEXT,
      a_number INTEGER,
      thirty_seven INTEGER`,
    dataToIterateOver: computers,
    valuesToInsert: [
      `computer_id`,
      `purchaseDate`, 
      `decommissionDate`, 
      `aNumber`, 
      37]
  }
);
```

## Documentation
The generateSqlTable function takes an object with the below properties.
1. The `tableName` is the name of the table.  What will be created, dropped, or inserted into.
1. The `columns` property contains sql code that would normally be in the parenthesis after the CREATE TABLE statment. 
```sql
`computer_id INTEGER PRIMARY KEY,
      purchase_date TEXT,
      decommission_date TEXT,
      a_number INTEGER,
      thirty_seven INTEGER`
```
1. The `dataToIterateOver` property contains an array of objects.
1. The `valuesToInsert` is an array containing integers, null, or strings.  These are the values that will be inserted into the columns specified in the `columns` property.  They are inserted in the same order that the columns are defined.  If the value is a string, it will be interpreted as a property of an individual object in the `dataToiterateOver`  property.  If the value is null or a number, it will be inserted as that exact value.
```js
generateSqlTable(
  {
    tableName: `<table name>`,
    columns: `<sql column code>`,
    dataToIterateOver: <Array of Objects>,
    valuesToInsert: [<integers, null, or strings]
  }
);
```
