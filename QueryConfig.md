## Introduction

The `QueryConfig` class serves as a foundation for configuring SQL queries, providing a way to define the behavior of queries across different DBMSs. It allows you to specify settings such as command timeout and formatting of names and strings. Classes derived from `QueryConfig` adapt these settings for specific DBMSs, ensuring that queries are generated and executed correctly.

## Available QueryConfigs

In SharpOrm, there are two non-abstract implementations of `QueryConfig`, each adapted for a specific DBMS (other classes can be created by the user to support more DBMSs):

### MysqlQueryConfig

- **Description**: The `MysqlQueryConfig` is used to configure SQL queries specifically for MySQL and SQLite.
- **Purpose**: This configuration ensures that the generated SQL queries comply with MySQL standards and practices, including name and string sanitization.
- **Instantiation**: `MysqlQueryConfig` can be instantiated directly to configure a query for MySQL.

### SqlServerQueryConfig

- **Description**: The `SqlServerQueryConfig` is used to configure SQL queries specifically for SQL Server.
- **Purpose**: This configuration ensures that the generated SQL queries comply with SQL Server standards and practices, including name and string sanitization.
- **Instantiation**: `SqlServerQueryConfig` can be instantiated directly to configure a query for SQL Server.

### SQLiteQueryConfig

- **Description**: The `SQLiteQueryConfig` is used to configure SQL queries specifically for SQLite.
- **Purpose**: This configuration ensures that the generated SQL queries comply with SQLite standards and practices, including name and string sanitization.
- **Instantiation**: `SQLiteQueryConfig` can be instantiated directly to configure a query for SQLite.

## Usage

These configurations should be used together with the [Connection Creators](https://github.com/gustavorviana/Sharp-Orm/wiki/Connection-Creators), utilizing the appropriate DbConnection for each configuration.

See the example below:

```csharp
using SharpOrm.Builder;
using SharpOrm.Connection;

// For SQLite
new SingleConnectionCreator<System.Data.SQLite.SQLiteConnection>(new SQLiteQueryConfig(false), connectionString);

// For MySQL
new SingleConnectionCreator<MySql.Data.MySqlClient.MySqlConnection>(new MysqlQueryConfig(false), connectionString);

// For Microsoft SQL Server
new SingleConnectionCreator(new SqlServerQueryConfig(false), connectionString);
```

For using SQLite, it is recommended to use the following package:

```
dotnet add package System.Data.SQLite.Core --version 1.0.118
```