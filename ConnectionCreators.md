## ConnectionCreators

`ConnectionCreators` are classes responsible for creating and configuring database connections. They encapsulate the necessary logic to initialize connections.

### Types of ConnectionCreators

#### SingleConnectionCreator

- **Purpose**: To create and manage a single connection to the database.
- **Common Use**: Ideal for applications that do not need multiple simultaneous connections or for environments where a single connection is sufficient.
- **Usage Example (local)**:
  ```csharp
  QueryConfig config = new {DBMS}QueryConfig();
  var creator = new SingleConnectionCreator(config, connectionString);
  ```
#### MultipleConnectionCreator

- **Purpose**: To create a new connection each time the `GetConnection` method is called.
- **Common Use**: Suitable for applications that require multiple simultaneous connections, such as in high-load or multi-threading scenarios.
- **Behavior**: Each call to the `GetConnection` method will return a new connection.
- **Usage Example**:
  ```csharp
  QueryConfig config = new {DBMS}QueryConfig();
  var creator = new MultipleConnectionCreator(config, connectionStrings);
  ```

### Implementation Example

#### SingleConnectionCreator

`SingleConnectionCreator` manages a single database connection. It can be used as follows:

```csharp
string connectionString = "your-connection-string";
QueryConfig config = new {DBMS}QueryConfig();
var singleCreator = new SingleConnectionCreator(config, connectionString);
using (var manager = new ConnectionManager(singleCreator))
{
    // Perform database operations
}
```