### Introduction

The `DbTable` class represents a table in a database and provides methods to create and manage these tables. It is part of the `SharpOrm.Builder` namespace.

### Table Creation

#### Creating a Temporary Table

To create a temporary table, use the static `Create` method of the `DbTable` class and set the `temporary` parameter to `true`. The temporary table will be deleted when `Dispose()` is called.

```csharp
using SharpOrm.Builder;
using SharpOrm.Connection;

public class Example
{
    public void CreateTemporaryTable()
    {
        // Define the table columns
        var columns = new TableColumnCollection
        {
            new TableColumn("Id", typeof(int)) { IsPrimaryKey = true },
            new TableColumn("Name", typeof(string))
        };

        // Create the temporary table
        using (var manager = new ConnectionManager())
        using (var tempTable = DbTable.Create("TempTable", true, columns, manager))
        {
            Query tempTableQuery = tempTable.GetQuery();
            // Use the table as needed
        }

        // Outside of the dispose, the table has been removed.
    }
}
```

#### Creating a Regular Table

To create a regular table, set the `temporary` parameter to `false`.

```csharp
using SharpOrm.Builder;
using SharpOrm.Connection;

public class Example
{
    public void CreateRegularTable()
    {
        // Define the table columns
        var columns = new TableColumnCollection
        {
            new TableColumn("Id", typeof(int)) { IsPrimaryKey = true },
            new TableColumn("Name", typeof(string))
        };

        using (var manager = new ConnectionManager())
        using (var table = DbTable.Create("RegularTable", false, columns, manager))
        {
            Query tempTableQuery = table.GetQuery();
            // Use the table as needed
        }
        // As it's not a temporary table, after releasing resources, the table will still exist.
    }
}
```

### Creating a Table Based on an Existing Table

You can create a table based on a query using the `Create` method that accepts a `Query` as a parameter.

```csharp
using SharpOrm.Builder;
using SharpOrm.Connection;

public class Example
{
    public void CreateTempTableBasedOnQuery()
    {
        // Define the base query
        var query = Query.ReadOnly().Select("Id", "Name");
        
        using (var manager = new ConnectionManager())
        using (var table = DbTable.Create("NewTempTableBasedOnQuery", true, query, manager))
        {
            Query tempTableQuery = table.GetQuery();
            // Use the table as needed
        }

        // Outside of the dispose, the table has been removed.
    }
}
```

### Public Properties and Methods

- **`RandomNameForTempTable`** (static property): Defines if temporary tables should have random names.
- **`Manager`** (property): Connection manager of the table.
- **`Name`** (property): Name of the table.
- **`Create`** (static method): Methods to create tables based on different parameters.
- **`Dispose`** (method): Releases the table resources and deletes it if it is temporary.