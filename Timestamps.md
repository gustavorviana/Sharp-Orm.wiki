Automatically manage creation and update timestamps for your models using the `HasTimestampAttribute`.

## Basic Usage

### Default Columns (CreatedAt, UpdatedAt)

```csharp
using SharpOrm;

[HasTimestamp]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }
}
```

### Custom Column Names

```csharp
[HasTimestamp(CreatedAtColumn = "created_at", UpdatedAtColumn = "updated_at")]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }

    [Column("created_at")]
    public DateTime CreatedAt { get; set; }

    [Column("updated_at")]
    public DateTime UpdatedAt { get; set; }
}
```

### Only CreatedAt

```csharp
[HasTimestamp(UpdatedAtColumn = null)]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

### Only UpdatedAt

```csharp
[HasTimestamp(CreatedAtColumn = null)]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public DateTime UpdatedAt { get; set; }
}
```

## Operations

### Insert

Automatically sets both `CreatedAt` and `UpdatedAt`:

```csharp
var query = new Query<Product>();
query.Insert(new Product { Name = "Test" });
// Sets CreatedAt and UpdatedAt to current DateTime
```

### Update

Automatically updates only `UpdatedAt`:

```csharp
var query = new Query<Product>();
query.Where(x => x.Id, 1);
query.Update(new Product { Name = "Updated" });
// Updates UpdatedAt to current DateTime, CreatedAt remains unchanged
```

## Using ModelMapper

You can configure timestamps using `ModelMapper`:

```csharp
var translation = new TranslationRegistry();
var mapper = new ModelMapper<Product>(translation);

// Both columns
mapper.HasTimeStamps("CreatedAt", "UpdatedAt");

// Only created
mapper.HasTimeStamps("CreatedAt", null);

// Only updated
mapper.HasTimeStamps(null, "UpdatedAt");

mapper.Build();
```

## Notes

- Timestamp columns must be `DateTime` type
- Default column names are `"CreatedAt"` and `"UpdatedAt"`
- Set column name to `null` to disable that timestamp
- Use `[Column]` attribute when property name differs from database column
- Timestamps are automatically set on insert/update operations
