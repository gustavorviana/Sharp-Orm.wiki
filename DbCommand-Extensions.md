## ExecuteEnumerable

The `ExecuteEnumerable<T>` extension executes a SQL command and returns the results as a collection of objects of the specified type `T`.

### Parameters

- `cmd`: The `DbCommand` to be executed.
- `registry` (optional): An instance of `TranslationRegistry` for data translation.
- `token` (optional): A cancellation token `CancellationToken`.
- `management` (optional): Connection management. The default value is `ConnectionManagement.LeaveOpen`.

### Connection Management

When the `management` parameter is set to `ConnectionManagement.LeaveOpen` (default), the user is responsible for closing the connection. If set to `ConnectionManagement.CloseOnEndOperation`, the connection will be automatically closed after the data is read.

### Usage Example

```csharp
using SharpOrm;
using SharpOrm.DataTranslation;
using System.Collections.Generic;
using System.Data.Common;

// Example usage with an existing DbCommand
DbCommand command = /* obtain DbCommand */;
TranslationRegistry translation = TranslationRegistry.Default;

IEnumerable<MyType> results = command.ExecuteEnumerable<MyType>(translation);

foreach (var result in results)
{
    Console.WriteLine(result);
}
```

## ExecuteArrayScalar

The `ExecuteArrayScalar<T>` extension executes a query and returns the first column of all rows in the result set.

### Parameters

- `cmd`: The `DbCommand` to be executed.
- `translationRegistry` (optional): An instance of `TranslationRegistry` for data translation.

### Return

- `IEnumerable<T>`: A collection of values from the first column of all rows.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.DataTranslation;
using System.Collections.Generic;

// Example usage with an existing DbCommand
DbCommand command = /* obtain DbCommand */;
TranslationRegistry translation = TranslationRegistry.Default;

IEnumerable<int> results = command.ExecuteArrayScalar<int>(translation);

foreach (var value in results)
{
    Console.WriteLine(value);
}
```

## ExecuteScalar

The `ExecuteScalar<T>` extension executes a query and returns the first column of the first row in the result set. All other columns and rows are ignored.

### Parameters

- `cmd`: The `DbCommand` to be executed.
- `translationRegistry` (optional): An instance of `TranslationRegistry` for data translation.

### Return

- `T`: The value of the first column of the first row in the result set.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.DataTranslation;

// Example usage with an existing DbCommand
DbCommand command = /* obtain DbCommand */;
TranslationRegistry translation = TranslationRegistry.Default;

int result = command.ExecuteScalar<int>(translation);
Console.WriteLine(result);
```

## SetQuery

The `SetQuery` extension applies an SQL query and its arguments to a command.

### Parameters

- `command`: The `DbCommand` to which the query will be applied.
- `query`: The query to be executed (use '?' to denote an argument).
- `args`: The arguments to be used in the query.

### Return

- `DbCommand`: The command with the query and arguments applied.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.Sql;

// Example usage with an existing DbCommand
DbCommand command = /* obtain DbCommand */;
command.SetQuery("SELECT * FROM MyTable WHERE Id = ?", 1);

// Now the command is ready to be executed
```

## SetExpression

The `SetExpression` extension applies an `SqlExpression` to a command.

### Parameters

- `command`: The `DbCommand` to which the expression will be applied.
- `expression`: The expression to be executed.

### Return

- `DbCommand`: The command with the expression applied.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.Sql;

// Example usage with an existing DbCommand
DbCommand command = /* obtain DbCommand */;
SqlExpression expression = new SqlExpression("SELECT * FROM MyTable WHERE Name = ?", "ExampleName");
command.SetExpression(expression);

// Now the command is ready to be executed
```

## SetCancellationToken

The `SetCancellationToken` extension applies a `CancellationToken` to a command, enabling safe operation cancellation.

### Parameters

- `command`: The `DbCommand` to which the token will be applied.
- `token`: A cancellation token `CancellationToken`.

### Return

- `DbCommand`: The command with the cancellation token applied.

### Usage Example

```csharp
using System.Data.Common;
using System.Threading;

// Example usage with an existing DbCommand
DbCommand command = /* obtain DbCommand */;
CancellationToken token = /* obtain CancellationToken */;

command.SetCancellationToken(token);

// Now the command is ready to be executed with cancellation support
```