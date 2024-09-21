## Introduction

SharpOrm provides the `TableMap<T>` class to perform manual mappings between your C# classes and database tables. This guide explains how to use this feature effectively with realistic examples.

## Initial Setup

To start using `TableMap<T>`, you need to:

1. Import the necessary namespaces:
   ```csharp
   using SharpOrm;
   using SharpOrm.Builder;
   ```
2. Instantiate `TableMap<T>` with your class and the translation registry:
   ```csharp
   var tableMap = new TableMap<Order>();
   ```

## Manual Property Mapping

### Simple Mapping

To map a simple property:

```csharp
tableMap.Property(x => x.Id, "id").SetKey(true);
tableMap.Property(x => x.OrderId, "order_id");
tableMap.Property(x => x.CustomerName, "customer_name");
tableMap.Property(x => x.TotalAmount, "total_amount");
tableMap.Property(x => x.OrderDate, "order_date");
```

### Nested Property Mapping

To map properties of nested objects:
```csharp
tableMap.Property(x => x.Customer.Id, "customer_id");
tableMap.Property(x => x.Customer.Address.Street, "customer_street");
tableMap.Property(x => x.Customer.Address.City, "customer_city");
tableMap.Property(x => x.ShippingDetails.Method, "shipping_method");
tableMap.Property(x => x.PaymentInfo.CardType, "payment_card_type");
```

## Building the Map

After defining all the mappings, call the `Build()` method:

```csharp
tableMap.Build();
```

This finalizes the mapping and creates the corresponding table structure.

## Data Reading

To read data using the mapping:

Use `Query<T>` to retrieve the data:
   ```csharp
   using (var q = new Query<Order>())
   {
      var order = q.FirstOrDefault();
      //...
   }
   ```

## Tips and Best Practices

1. **Consistent Mapping**: Keep the mapping consistent throughout your application to avoid confusion.

2. **Column Names**: Use clear and descriptive column names in the database.

3. **Complex Properties**: For complex or nested properties, consider using prefixes that reflect the structure (e.g., "customer_street", "payment_card_type").

4. **Error Checking**: After mapping, ensure all necessary properties have been mapped correctly.

5. **Documentation**: Maintain clear documentation of mappings, especially for complex objects.

## Complete Example

```csharp
public class Order
{
    public int OrderId { get; set; }
    public string CustomerName { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime OrderDate { get; set; }
    public Customer Customer { get; set; }
    public ShippingDetails ShippingDetails { get; set; }
    public PaymentInfo PaymentInfo { get; set; }
}

public class Customer
{
    public int Id { get; set; }
    public Address Address { get; set; }
}

public class Address
{
    public string Street { get; set; }
    public string City { get; set; }
}

public class ShippingDetails
{
    public string Method { get; set; }
}

public class PaymentInfo
{
    public string CardType { get; set; }
}

var tableMap = new TableMap<Order>(TranslationRegistry.Default);

// Property mapping
tableMap.Property(x => x.OrderId, "order_id");
tableMap.Property(x => x.CustomerName, "customer_name");
tableMap.Property(x => x.TotalAmount, "total_amount");
tableMap.Property(x => x.OrderDate, "order_date");
tableMap.Property(x => x.Customer.Id, "customer_id");
tableMap.Property(x => x.Customer.Address.Street, "customer_street");
tableMap.Property(x => x.Customer.Address.City, "customer_city");
tableMap.Property(x => x.ShippingDetails.Method, "shipping_method");
tableMap.Property(x => x.PaymentInfo.CardType, "payment_card_type");

// Build the map
tableMap.Build();

using var q = new Query<Order>();
var order = q.FirstOrDefault();

// Use the instance
if (order != null)
{
    Console.WriteLine($"Order ID: {order.OrderId}");
    Console.WriteLine($"Customer: {order.CustomerName}");
    Console.WriteLine($"Total Amount: {order.TotalAmount:C}");
    Console.WriteLine($"Order Date: {order.OrderDate:d}");
    Console.WriteLine($"Shipping Method: {order.ShippingDetails.Method}");
    Console.WriteLine($"Payment Card Type: {order.PaymentInfo.CardType}");
    Console.WriteLine($"Customer Address: {order.Customer.Address.Street}, {order.Customer.Address.City}");
}
```