# QueryConfig

## Introduction

The `QueryConfig` class serves as a base for configuring SQL queries, providing a way to define the behavior of queries in different DBMS. It allows you to specify settings such as command timeout and formatting of names and strings. Derived classes of `QueryConfig` adapt these settings for specific DBMS, ensuring that queries are generated and executed correctly.

## Available QueryConfigs

In SharpOrm, there are two non-abstract implementations of `QueryConfig`, each tailored to a specific DBMS (other classes can be created by the user to support more DBMS):

### MysqlQueryConfig

- **Description**: `MysqlQueryConfig` is used to configure SQL queries specifically for MySQL and SQLite.
- **Purpose**: This configuration ensures that the generated SQL queries comply with the standards and practices of MySQL, including the sanitization of names and strings.
- **Instantiation**: `MysqlQueryConfig` can be instantiated directly to configure a query for MySQL.

### SqlServerQueryConfig

- **Description**: `SqlServerQueryConfig` is used to configure SQL queries specifically for SQL Server.
- **Purpose**: This configuration ensures that the generated SQL queries comply with the standards and practices of SQL Server, including the sanitization of names and strings.
- **Instantiation**: `SqlServerQueryConfig` can be instantiated directly to configure a query for SQL Server.