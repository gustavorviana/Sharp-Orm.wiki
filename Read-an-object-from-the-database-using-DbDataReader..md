## Reading Objects with MappedObject

To read an object at the current position of the `DbDataReader`, we use the `Read<T>` method of the `MappedObject` class.

### Parameters

- `reader`: The `DbDataReader` that contains the data to be read.
- `registry` (optional): An instance of `TranslationRegistry` for data translation.

### Return

- `T`: The mapped object of the specified type `T`.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.DataTranslation.Reader;

// Example usage with an existing DbDataReader
DbDataReader reader = /* obtain DbDataReader */;
var objeto = MappedObject.Read<MeuTipo>(reader);
```

## Reading Dynamic Objects with MappedDynamic

To read a dynamic object, we use the `MappedDynamic` class.

### Instance Creation

### Parameters

- `reader`: The `DbDataReader` that contains the data to be read.
- `registry` (optional): An instance of `TranslationRegistry` for data translation.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.DataTranslation.Reader;

// Example usage with an existing DbDataReader
DbDataReader reader = /* obtain DbDataReader */;
MappedDynamic mappedDynamic = new MappedDynamic(reader);
```

To read the data, we use the `Read` method:

### Parameters

- `reader`: The `DbDataReader` that contains the data to be read.

### Return

- `dynamic`: The dynamic object read.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.DataTranslation.Reader;

// Example usage with an existing DbDataReader
DbDataReader reader = /* obtain DbDataReader */;
MappedDynamic mappedDynamic = new MappedDynamic(reader);
dynamic objetoDinamico = mappedDynamic.Read(reader);
```

## Reading Objects as IEnumerable with DataReaderEnumerable

To read objects from a `DbDataReader` as an `IEnumerable`, we use the `DataReaderEnumerable<T>` class.

### Parameters

#### Implementation

- `reader`: The `DbDataReader` that contains the data to be read.
- `registry` (optional): An instance of `TranslationRegistry` for data translation.
- `enqueueable` (optional): An instance of `IFkQueue` for foreign key queuing.

### Usage Example

```csharp
using System.Data.Common;
using SharpOrm.Collections;
using SharpOrm.DataTranslation.Reader;

// Example usage with an existing DbDataReader
DbDataReader reader = /* obtain DbDataReader */;
var enumerable = new DataReaderEnumerable<MeuTipo>(reader);

// Iterating over the objects
foreach (var item in enumerable)
{
    Console.WriteLine(item);
}
```