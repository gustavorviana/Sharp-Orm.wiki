## Overview
By default, the `SharpOrm.Builder.QueryConfig.ApplyGeneratedKey` property is set to `true`.

The `ApplyGeneratedKey` property specifies whether the `Query<T>` class should update the primary key of an object when the `.Insert(T)` method is called. This update uses the value returned by the database after the insert operation.

## Configuration Steps

To modify this behavior, adjust the `ApplyGeneratedKey` property as follows:

### Example: Prevent Primary Key Modification

```csharp
using SharpOrm.Builder;

// Create a QueryConfig instance and set ApplyGeneratedKey to false
var config = new {DBMS}QueryConfig() {
    ApplyGeneratedKey = false
};
```

### Example: Default Behavior (Modify Primary Key)

```csharp
using SharpOrm.Builder;

// Use the default QueryConfig instance
var config = new {DBMS}QueryConfig(); // ApplyGeneratedKey is true by default
```

## When to Use This Configuration as true

  - When the database generates a primary key value (e.g., an auto-increment field) that needs to be reflected in your object.
