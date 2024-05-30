### Attributes

1. **QueryIgnoreAttribute**: This attribute is used to mark a constructor that should not be used for creating instances of the class. This is useful when there are multiple constructors, and only some of them should be used to create objects from database queries.

2. **ConstructorColumnAttribute**: This attribute specifies the name of the parameter that corresponds to a column in the database. It helps map the constructor parameters to the column values of a query, facilitating the creation of an instance with the correct data.

### Constructor Rules

1. **Parameter Matching**: For `struct` and `record` types, the first constructor that has all parameters with names and types matching the columns of the `DbDataReader` will be used. This ensures that all necessary data to create the instance is available.

2. **Constructor Support**:
   - Only `struct` and `record` support constructors with arguments. This allows initializing these types with specific values.
   - For `class` types, only parameterless constructors are supported. This means that to create an instance of a class from the database, the class must have a default (parameterless) constructor.

3. **Value Translation**: The values passed to the constructor are translated using the `TranslationRegistry`, similar to the translation of field and property values. This ensures that the data obtained from the database is converted to the appropriate types before being used in the constructor.

### Structures and Records

- For `struct` and `record` types, all fields of the constructor being used must be present in the query result. If any field is missing, a `NotSupportedException` will be thrown. This guarantees that a complete and valid instance of the type is being created from the database data.