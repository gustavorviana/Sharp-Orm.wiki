Sharp-ORM library provides comprehensive support for pagination of query results, allowing you to split large datasets into manageable pages.

## Table of Contents

- [Basic Concepts](#basic-concepts)
- [Pagination Methods](#pagination-methods)
  - [Skip and Take](#skip-and-take)
  - [Page](#page)
  - [Paginate](#paginate)
- [Pager Class](#pager-class)
- [PageCalculator](#pagecalculator)
- [Practical Examples](#practical-examples)

## Basic Concepts

Pagination in Sharp-ORM is **one-based**, meaning the first page is page 1, not 0.

### Terminology

- **Page**: Current page number (starts at 1)
- **PageSize/PeerPage**: Number of items per page
- **Offset**: Number of records to skip
- **Limit**: Maximum number of records to return
- **Total**: Total number of available records
- **Pages**: Total number of available pages

## Pagination Methods

### Skip and Take

The `Skip` and `Take` methods provide manual control over offset and limit.

```csharp
using SharpOrm;

using (var query = new Query<User>())
{
    // Skip the first 10 records and return the next 5
    var users = query
        .Skip(10)
        .Take(5)
        .Get();
}
```

**Features:**
- `Skip(count)`: Sets the offset (number of records to skip)
- `Take(count)`: Sets the limit (number of records to return)
- Returns `Query<T>` for method chaining
- Useful for granular control over offset/limit

### Page

The `Page` method simplifies pagination by automatically calculating the offset based on the page number.

```csharp
using SharpOrm;

using (var query = new Query<User>())
{
    // Returns page 3 with 20 items per page
    // Offset will be calculated as: (3 - 1) * 20 = 40
    var users = query
        .Page(page: 3, pageSize: 20)
        .Get();
}
```

**Features:**
- Page number is **one-based** (starts at 1)
- Automatically calculates: `offset = (page - 1) * pageSize`
- Throws `ArgumentException` if page < 1 or pageSize < 1
- Returns `Query<T>` for method chaining
- Does not execute COUNT to get the total number of records

### Paginate

The `Paginate` method creates a `Pager<T>` object that manages complete pagination, including page navigation.

#### Basic Signature

```csharp
using SharpOrm;

using (var query = new Query<User>())
{
    query.OrderBy(u => u.Id); // Recommended ordering

    // Returns a Pager with 10 items per page, on page 1
    using (var pager = query.Paginate(peerPage: 10, currentPage: 1))
    {
        Console.WriteLine($"Total records: {pager.Total}");
        Console.WriteLine($"Total pages: {pager.Pages}");
        Console.WriteLine($"Current page: {pager.CurrentPage}");
        Console.WriteLine($"Items on page: {pager.Count}");

        foreach (var user in pager)
        {
            Console.WriteLine(user.Name);
        }
    }
}
```

#### With Custom Count Column

For queries with `DISTINCT` or complex aggregations, you can specify the count column:

```csharp
using SharpOrm;

using (var query = new Query<User>())
{
    query.Select(u => u.Name);
    query.Distinct = true;
    query.OrderBy(u => u.Name);

    // Using Column
    using (var pager = query.Paginate(10, 1, (Column)"COUNT(DISTINCT Name)"))
    {
        // ...
    }
}
```

#### Async Method

```csharp
using SharpOrm;

using (var query = new Query<User>())
{
    query.OrderBy(u => u.Id);

    using (var pager = await query.PaginateAsync(peerPage: 10, currentPage: 1))
    {
        // ...
    }
}
```

#### PaginateRows (Untyped Query)

For untyped queries, use the `PaginateRows` method:

```csharp
using SharpOrm;

using (var query = new Query("Users"))
{
    query.OrderBy("Id");

    using (var pager = query.PaginateRows(peerPage: 10, currentPage: 1))
    {
        foreach (Row row in pager)
        {
            Console.WriteLine(row["Name"]);
        }
    }
}
```

## Pager Class

The `Pager<T>` class is an advanced pagination object that implements `IReadOnlyList<T>` and `IDisposable`.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `CurrentPage` | `int` | Current page number (one-based) |
| `Pages` | `int` | Total number of available pages |
| `Total` | `long` | Total number of records across all pages |
| `Count` | `int` | Number of items on the current page |
| `this[int index]` | `T` | Indexed access to page items |

### Navigation Methods

#### GoToPage

Navigates to a specific page.

```csharp
using (var pager = query.Paginate(10, 1))
{
    Console.WriteLine($"Page {pager.CurrentPage}: {pager.Count} items");

    // Navigate to page 3
    pager.GoToPage(3);
    Console.WriteLine($"Page {pager.CurrentPage}: {pager.Count} items");

    // Async version
    await pager.GoToPageAsync(4);
}
```

**Exceptions:**
- `ArgumentOutOfRangeException`: If the requested page is < 1 or > Pages

#### SetPeerPage

Changes the number of items per page.

```csharp
using (var pager = query.Paginate(10, 1))
{
    Console.WriteLine($"{pager.Pages} pages with 10 items each");

    // Change to 20 items per page
    pager.SetPeerPage(20);
    Console.WriteLine($"{pager.Pages} pages with 20 items each");

    // If current page goes out of range, it automatically adjusts
    // Async version
    await pager.SetPeerPageAsync(25);
}
```

**Behavior:**
- Recalculates the total number of pages
- If the current page becomes greater than the new total pages, automatically adjusts to the last page
- Throws `ArgumentOutOfRangeException` if value < 1

#### Refresh

Reloads the data for the current page.

```csharp
using (var pager = query.Paginate(10, 1))
{
    // ... some operation that modifies data in the database

    // Reload the current page
    pager.Refresh();

    // Async version
    await pager.RefreshAsync();
}
```

### Iteration

`Pager<T>` implements `IEnumerable<T>`, allowing direct iteration:

```csharp
using (var pager = query.Paginate(10, 1))
{
    // Using foreach
    foreach (var item in pager)
    {
        Console.WriteLine(item.Name);
    }

    // Using LINQ
    var names = pager.Select(x => x.Name).ToList();

    // Indexed access
    var firstItem = pager[0];
    var secondItem = pager[1];
}
```

### Resource Disposal

`Pager<T>` is disposable and should be used with `using`:

```csharp
// Recommended
using (var pager = query.Paginate(10, 1))
{
    // Use pager
}

// Or with C# 8+ using declaration
using var pager = query.Paginate(10, 1);
// Use pager
```

## PageCalculator

The `PageCalculator` class provides utilities for pagination-related calculations.

### Constructor

```csharp
using SharpOrm;

var calculator = new PageCalculator(size: 95, peerPage: 10);
```

**Exceptions:**
- `ArgumentOutOfRangeException`: If size ≤ 0 or peerPage ≤ 0

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `Size` | `long` | Total number of records |
| `Pages` | `long` | Total number of pages |
| `PeerPage` | `long` | Items per page |

### Methods

#### CalcPages (Static)

Calculates the total number of pages.

```csharp
int totalPages = PageCalculator.CalcPages(size: 95, peerPage: 10);
// Result: 10 pages (rounded up)
```

#### GetSize

Returns the number of items on a specific page.

```csharp
var calculator = new PageCalculator(size: 95, peerPage: 10);

int sizeOfPage1 = calculator.GetSize(1);  // 10
int sizeOfPage10 = calculator.GetSize(10); // 5 (last page)
```

#### GetStartIndex

Returns the starting index (zero-based) of a page.

```csharp
var calculator = new PageCalculator(size: 95, peerPage: 10);

long startIndex1 = calculator.GetStartIndex(1);  // 0
long startIndex2 = calculator.GetStartIndex(2);  // 10
long startIndex3 = calculator.GetStartIndex(3);  // 20
```