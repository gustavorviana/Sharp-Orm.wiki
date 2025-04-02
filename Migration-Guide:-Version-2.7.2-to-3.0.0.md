# Breaking Changes
# Nested Class Mapping Behavior

In version 3.0.0, the automatic mapping of nested classes is no longer enabled by default for all elements. This represents a significant change from version 2.7.2 where nested classes were automatically mapped.

#### Required Action

To ensure all properties of nested objects are mapped automatically, you must explicitly set the `NestedMapMode` to `All` in your `QueryConfig`:

## Global Configuration Alternative

It is necessary to alter globally the `NestedMapMode` to `All` in your application startup:

```csharp
ConnectionCreator.Default = new MultipleConnectionCreator(new {DBMS}QueryConfig(true)
{
    NestedMapMode = NestedMode.All
}, ConnStr);
```

This configuration ensures that all properties of nested objects are automatically mapped throughout your entire application without having to specify it for each individual query.

### Additional Considerations

- If you only need specific nested properties mapped, consider using `NestedMode.Attribute` and explicitly include the properties you need.
- This change was made to improve performance by reducing unnecessary object mapping.
- Review your existing queries to identify where nested properties are being used and update accordingly.

# AutoCommit Behavior

In version 3.0.0, a new property `AutoCommit` was introduced to the `ConnectionCreator` class. This property is set to `false` by default, which represents a significant change from version 2.7.2 where commits were handled automatically.

#### Problem

In previous versions, the system would automatically commit transactions without explicit configuration. With version 3.0.0, since `AutoCommit = false` by default, legacy code that relies on automatic transaction commits will fail to work properly.

#### Required Action

To maintain backward compatibility with code that expects automatic transaction commits, you must explicitly set the `AutoCommit` property to `true` in one of the following ways:

### Option 1: Global Configuration

Set `AutoCommit` to `true` globally in your application startup:

```csharp
ConnectionCreator.Default = new MultipleConnectionCreator(new {DBMS}QueryConfig(true), ConnStr)
{ 
    AutoCommit = true 
};
```

### Option 2: Per-Transaction Configuration

Alternatively, you can set `AutoCommit` to `true` when creating a new `ConnectionCreator` instance:

```csharp
var connectionCreator = new MultipleConnectionCreator(queryConfig, connectionString)
{
    AutoCommit = true
};
```

Then use this instance to create your ConnectionManager:

```csharp
using (var connection = connectionCreator.GetManager())
{
    // Your transaction code
    // No need to call Commit() explicitly
}
```

## Migration Strategy

1. **Identify Affected Code**: Review your codebase to identify all locations where transactions are used without explicit commit calls.

2. **Choose the Right Approach**:
   - If most of your application relies on automatic commits, use the global configuration (Option 1).
   - If only specific parts need automatic commits, create dedicated ConnectionCreator instances with AutoCommit set to true.

3. **Testing**: Thoroughly test your application after making these changes to ensure all transactions behave as expected.

## Example: Before and After

### Before (Version 2.7.2)

```csharp
using (var connection = new ConnectionManager(IsolationLevel.ReadCommitted))
{
    // Your transaction code
    // Changes would be committed automatically
}
```

### After (Version 3.0.0)

```csharp
// With global configuration:
ConnectionCreator.Default = new MultipleConnectionCreator(new SqlQueryConfig(true) 
{ 
    NestedMapMode = NestedMode.All
}, ConnStr)
{
    AutoCommit = true 
};

using (var connection = new ConnectionManager(IsolationLevel.ReadCommitted))
{
    // Your transaction code
    // Changes will be committed automatically as before
}

// OR with custom ConnectionCreator:
var connectionCreator = new MultipleConnectionCreator(queryConfig, connectionString)
{
    AutoCommit = true
};

using (var connection = connectionCreator.GetManager(IsolationLevel.ReadCommitted))
{
    // Your transaction code
    // Changes will be committed automatically as before
}
```

```csharp
// Option 1: With QueryConfig and DbTransaction
using (var connection = new ConnectionManager(queryConfig, dbTransaction, autoCommit: true))
{
    // Your transaction code
    // Changes will be committed automatically as before
}

// Option 2: With QueryConfig and DbConnection
using (var connection = new ConnectionManager(queryConfig, dbConnection, autoCommit: true))
{
    // Your transaction code
    // Changes will be committed automatically as before
}

// Option 3: With openTransaction
using (var connection = new ConnectionManager(openTransaction: true, autoCommit: true))
{
    // Your transaction code
    // Changes will be committed automatically as before
}
```

## Combined Configuration

If you also need to handle both the NestedMapMode and AutoCommit changes, you should configure them as follows:

```csharp
ConnectionCreator.Default = new MultipleConnectionCreator(new {DBMS}SqlQueryConfig(true) 
{ 
    NestedMapMode = NestedMode.All
}, ConnStr)
{ 
    AutoCommit = true 
};
```

This ensures your application maintains both the automatic mapping of nested classes and the automatic commit behavior from version 2.7.2.