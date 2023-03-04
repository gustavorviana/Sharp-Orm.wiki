# Deleting data
To delete data in a table, use the Delete method of the Query class:

```cs
using (var query = new Query("mytable"))
{
    query.Where("column", "=", "value");
    int rowsAffected  = changedquery.Delete();
}
```