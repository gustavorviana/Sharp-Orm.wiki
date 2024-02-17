# Using HasMany for Table Relationships

## Introduction
This page details the use of the `HasMany` attribute to create one-to-many relationships between tables in object-oriented programming. This method is often applied in ORM (Object-Relational Mapping) frameworks to map relationships between database tables.

## Key Concepts
- **HasMany**: An attribute used to define a one-to-many relationship between two tables.
- **foreignKey**: A string specifying the name of the column in the child table, used to relate to the parent table.
- **localKey**: An optional string defining the column in the parent table, used to establish the relationship with the child table.

## Implementation Example

### Order Class
The `Order` class represents the main table `Orders`. It has an `Items` property that uses the `HasMany` attribute to establish a relationship with the `OrderItems` table.

```csharp
[Table("Orders")]
private class Order
{
    public int Id { get; set; }

    [HasMany("order_id")]
    public OrderItem[] Items { get; set; }
}
```

### OrderItem  Class
The OrderItem class represents the associated table OrderItems. The OrderId column, marked with the Column attribute, is the foreignKey that connects OrderItem to Order.

```csharp
[Table("OrderItems")]
private class OrderItem
{
    public int Id { get; set; }

    [Column("order_id")]
    public int OrderId { get; set; }

    public int Value { get; set; }
}
```