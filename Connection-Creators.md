## ConnectionCreators

`ConnectionCreators` are classes responsible for creating and configuring database connections. They encapsulate the logic necessary to initialize the connections.

See the available settings for DBMS (databases) in the [QueryConfig documentation](https://github.com/gustavorviana/Sharp-Orm/wiki/QueryConfig).

### Variables

#### AutoOpenConnection
```csharp
/// <summary>
/// Opens the connection when calling the <see cref="GetConnection"/> function.
/// </summary>
public bool AutoOpenConnection { get; set; }
```
- **Description**: If `true`, the connection will be automatically opened when calling the `GetConnection` function.
- **Common Use**: Facilitates the automatic opening of connections, avoiding the need to manually open them for operations that require an active connection at the start.

#### Management
```csharp
/// <summary>
/// Type of connection management.
/// </summary>
public ConnectionManagement Management { get; set; } = ConnectionManagement.CloseOnEndOperation;
```
- **Description**: Defines how the connection will be managed, either being closed at the end of each operation or kept open for reuse.
- **Common Use**: Controls the connection closing behavior, helping to optimize performance and resource usage.


### Types of ConnectionCreators

#### SingleConnectionCreator

- **Purpose**: Create and manage a single database connection.
- **Common Use**: Ideal for applications that do not require multiple simultaneous connections or for environments where a single connection is sufficient.
- **Usage Example (local)**:
  ```csharp
  QueryConfig config = new {DBMS}QueryConfig();
  var creator = new SingleConnectionCreator(config, connectionString);
  ```

#### MultipleConnectionCreator

- **Purpose**: Create a new connection every time the `GetConnection` method is called.
- **Common Use**: Suitable for applications that require multiple simultaneous connections, such as in high-load or multi-threading scenarios.
- **Behavior**: Each call to the `GetConnection` method will return a new connection.
- **Usage Example**:
  ```csharp
  QueryConfig config = new {DBMS}QueryConfig();
  var creator = new MultipleConnectionCreator(config, connectionStrings);
  ```

### Implementation Example


#### SingleConnectionCreator

The `SingleConnectionCreator` manages a single database connection. It can be used as follows:

```csharp
string connectionString = "your-connection-string";
QueryConfig config = new {DBMS}QueryConfig();
var singleCreator = new SingleConnectionCreator(config, connectionString);
using (var manager = new ConnectionManager(singleCreator))
{
    // Perform database operations
}
```