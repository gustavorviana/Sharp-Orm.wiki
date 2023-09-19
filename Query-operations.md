# Inserting data

```cs
using (var query = new Query("mytable"))
{
    int rowId = query.Insert(
        new Cell("column1", "value1"), 
        new Cell("column2", "value2")
    );
}
```

# Inserting multiple data
To insert multiple data in a table, use the BulkInsert method of the Query class:

```cs
using(Query query = new Query("Users"))
{
    query.BulkInsert(
        new Row(new Cell("column1", "newvalue1")),
        new Row(...),
        new Row(...)
    );
}
```

# Updating data
To update data in a table, use the Update method of the Query class:

```cs
using (var query = new Query("mytable"))
{
    query.Where("column", "=", "value");
    int rowsAffected = query.Update(
        new Cell("column1", "newvalue1"),
        new Cell("column2", "newvalue2")
    );
}
```

# Select data
To select data in a table, use the FirstRow or ReadRows method of the Query class:

```cs
using (var query = new Query("mytable"))
{
    query.Where("column", "=", "value");
    Row row = query.FirstRow();//To select one row
    Row[] rows = query.ReadRows();//To select all rows
}
```

# Deleting data
To delete data in a table, use the Delete method of the Query class:

```cs
using (var query = new Query("mytable"))
{
    query.Where("column", "=", "value");
    int rowsAffected = query.Delete();
}
```

# Updating or inserting data
Update a row if it already exists or insert if it doesn't exist.

'new string[] { "status" }' indicates which column should be used to check if the value exists in order to update or insert; in this case, the checked column is 'status'."
```cs
using (var query = new Query("mytable"))
{
    query.Upsert(new Row(new Cell("status", 1), new Cell("name", "My name")), new string[] { "status" });
}
```