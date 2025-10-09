Soft delete is a pattern where records are marked as deleted instead of being permanently removed from the database. Sharp ORM provides built-in support for soft delete through the `SoftDeleteAttribute`.

## Basic Usage

### Default Column (deleted)

```csharp
using SharpOrm;

[SoftDelete]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public bool Deleted { get; set; }
}
```

### Custom Column Name

```csharp
[SoftDelete("is_deleted")]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }

    [Column("is_deleted")]
    public bool IsDeleted { get; set; }
}
```

### With Deletion Date

```csharp
[SoftDelete(DateColumnName = "deleted_at")]
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public bool Deleted { get; set; }

    [Column("deleted_at")]
    public DateTime? DeletedAt { get; set; }
}
```

## Operations

### Delete (Soft Delete)

```csharp
var query = new Query<Product>();
query.Where(x => x.Id, 1);
query.Delete();
```

### Select

```csharp
// Only non-deleted records (default)
var query = new Query<Product>();
var products = query.Get();

// Include deleted records
var query = new Query<Product> { Trashed = Trashed.With };
var allProducts = query.Get();

// Only deleted records
var query = new Query<Product> { Trashed = Trashed.Only };
var deletedProducts = query.Get();
```

### Restore

```csharp
var query = new Query<Product> { Trashed = Trashed.Only };
query.Where(x => x.Id, 1);
query.Restore();
```

### Force Delete (Permanent)

```csharp
var query = new Query<Product>();
query.Where(x => x.Id, 1);
query.ForceDelete();
```

## Trashed Options

- **`Trashed.Except`** (default): Returns only non-deleted records
- **`Trashed.With`**: Returns all records (deleted and non-deleted)
- **`Trashed.Only`**: Returns only deleted records

## Notes

- The soft delete column must be a boolean/bit type
- Default column name is `"deleted"` if not specified
- Use `[Column]` attribute when property name differs from database column
- `ForceDelete()` bypasses soft delete and permanently removes records
