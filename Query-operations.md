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