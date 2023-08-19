# SqlConverter Attribute

Welcome to the documentation for using the `SqlConverter` attribute in your C# project. This guide will help you understand how to utilize this attribute to associate a custom translator with a property.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Using the SqlConverter Attribute](#using-the-sqlconverter-attribute)
3. [Creating a Custom SqlTranslator](#creating-a-custom-sqltranslator)
4. [Example Usage](#example-usage)

## Getting Started

1. **Import Necessary Namespace:**

   Import the relevant namespace that contains the `SqlConverter` class.

```csharp
public class YourClass
{
    [SqlConverter(typeof(ZeroToNullSqlTranslator))]
    public int MyNumber { get; set; }
}
```

2. **Implement a Custom Translator:**
Ensure the custom translator class (e.g., `ZeroToNullSqlTranslator`) implements the `ISqlTranslation` interface.

```csharp
/// <summary>
/// Implementation of ISqlTranslation for translating zero values to null in SQL operations.
/// </summary>
public class ZeroToNullSqlTranslator : ISqlTranslation
{
    /// <summary>
    /// Determines if the provided type can be processed by this translator.
    /// </summary>
    /// <param name="type">The type to check.</param>
    /// <returns>True if the type is int or long, otherwise false.</returns>
    public bool CanWork(Type type) => type == typeof(int) || type == typeof(long);

    /// <summary>
    /// Translates a SQL value to its corresponding C# value, handling DBNull.
    /// </summary>
    /// <param name="value">The SQL value.</param>
    /// <param name="expectedType">The expected C# type.</param>
    /// <returns>The translated value.</returns>
    public object FromSqlValue(object value, Type expectedType)
    {
        if (!(value is DBNull))
            return value;

        if (expectedType == typeof(long))
            return 0L;

        return 0;
    }

    /// <summary>
    /// Translates a C# value to its corresponding SQL value, converting zero values to null.
    /// </summary>
    /// <param name="value">The C# value.</param>
    /// <param name="type">The type of the C# value.</param>
    /// <returns>The translated value.</returns>
    public object ToSqlValue(object value, Type type)
    {
        if (value is int intV && intV == 0 || value is long longV && longV == 0)
            return null;

        return value;
    }
}
```

3. **Use the Property: Whenever you access or set the `MyNumber` property, the custom translator will be used to perform data translation.**

## Using the SqlConverter Attribute

The `SqlConverter` attribute is applied to a property to specify a custom translator for that property. It associates the property with the specified translator class, enabling you to control data translation behavior.

## Creating a Custom SqlTranslator
The `ZeroToNullSqlTranslator` class in this example is a custom translator that converts zero values to null in SQL operations. You can create your own custom translators based on the requirements of your project.

## Example Usage

Here's a simple example of how to use the property configured with the `SqlConverter` attribute:


```csharp
// Create an instance of your class
YourClass instance = new YourClass();

// Assign a value to the property
instance.MyNumber = value;

// The custom translator will be used to translate the value

// Access the value of the property
var translatedValue = instance.MyNumber;
```