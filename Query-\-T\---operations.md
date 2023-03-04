### Example class
```cs
public class User {
    public int Id { get; set; }
    public int Name { get; set; }
}
```

# Inserting data

```cs
using (var query = new Query<User>())
{
    int rowId = query.Insert(new User{ Name = "User name" });
}
```

# Inserting multiple data
To insert multiple data in a table, use the BulkInsert method of the Query class:

```cs
using (var query = new Query<User>())
{
    query.BulkInsert(new User{ Name = "User name" }, new User{ Name = "User name 2" }, new User{ Name = "User name 3" });
}
```

# Updating data
To update data in a table, use the Update method of the Query class:

```cs
using (var query = new Query<User>())
{
    query.Where("Id", "=", 1);
    int rowsAffected = query.Update(new Cell("name", "User name 2"));
}
```
Another way to perform an update:

```cs
using (var query = new Query<User>())
{
    query.Where("Id", "=", 1);
    int rowsAffected = query.Update(new User{ Name = "User name 2" });
}
```

# Select data
To select data in a table, use the FirstRow or ReadRows method of the Query class:

```cs
using (var query = new Query<User>())
{
    query.Where("Id", "=", 1);
    User user = query.FirstOrDefault();//To select one model
    User[] users = query.Get();//To select all models
}
```

# Deleting data
To delete data in a table, use the Delete method of the Query class:

```cs
using (var query = new Query<User>())
{
    query.Where("Id", "=", 1);
    int rowsAffected = query.Delete();
}
```