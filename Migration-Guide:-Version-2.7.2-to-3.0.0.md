# Migration Guide: Version 2.7.2 to 3.0.0

## Breaking Changes

### Nested Class Mapping Behavior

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

## Additional Considerations

- If you only need specific nested properties mapped, consider using `NestedMode.Attribute` and explicitly include the properties you need.
- This change was made to improve performance by reducing unnecessary object mapping.
- Review your existing queries to identify where nested properties are being used and update accordingly.