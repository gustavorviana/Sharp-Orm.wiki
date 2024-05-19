# ConnectionManager

## 1. Introduction

The `ConnectionManager` class is responsible for managing database connections and transactions. It allows for the creation, configuration, and control of connections efficiently, ensuring that resources are managed correctly. There are various ways to instantiate the `ConnectionManager` depending on the specific needs of your application.

## 2. Instantiating ConnectionManager

### Standard Instantiation

The simplest way to instantiate a `ConnectionManager` is by using the default constructor. This approach uses the manager's default settings.

```csharp
public ConnectionManager(bool openTransaction = false)
```

- **Parameters**:
  - `openTransaction` (optional): Specifies whether a transaction should be automatically opened. The default is `false`.

```csharp
var connectionManager = new ConnectionManager();
```

### Using ConnectionCreator

You can instantiate a `ConnectionManager` using a `ConnectionCreator`. This allows you to customize the connection creation based on the settings provided by the `ConnectionCreator`.

```csharp
public ConnectionManager(ConnectionCreator creator, bool openTransaction = false)
```

- **Parameters**:
  - `creator`: Instance of `ConnectionCreator` used to create the connection.
  - `openTransaction` (optional): Specifies whether a transaction should be automatically opened. The default is `false`.

```csharp
var creator = new SingleConnectionCreator(connectionString);
var connectionManager = new ConnectionManager(creator);
```

### Using an Existing Transaction

This constructor allows you to create an instance of `ConnectionManager` using a `QueryConfig` and an existing database transaction (`DbTransaction`).

```csharp
public ConnectionManager(QueryConfig config, DbTransaction transaction)
```

- **Parameters**:
  - `config`: Instance of `QueryConfig` that defines the query settings.
  - `transaction`: Instance of an existing `DbTransaction`.

#### Description:
- **Purpose**: Allows managing a database connection using specific query settings and an existing transaction.
- **Common Use**: Ideal for situations where a transaction is manually started and you want to manage that transaction with `ConnectionManager`.

### Using an Existing Connection

This constructor allows you to create an instance of `ConnectionManager` using a `QueryConfig` and an existing database connection (`DbConnection`).

```csharp
public ConnectionManager(QueryConfig config, DbConnection connection)
```

- **Parameters**:
  - `config`: Instance of `QueryConfig` that defines the query settings.
  - `connection`: Instance of an existing `DbConnection`.

#### Description:
- **Purpose**: Allows managing a database connection using specific query settings.
- **Common Use**: Ideal for situations where a connection is manually established and you want to manage that connection with `ConnectionManager`.