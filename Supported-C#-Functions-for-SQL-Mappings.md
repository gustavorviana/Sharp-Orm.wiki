This document outlines the C# string functions that are mapped to SQL expressions for use in **SELECT**, **WHERE**, and **GROUP BY** clauses when writing lambda expressions with SharpOrm. These mappings simplify the translation of C# methods into SQL for MySQL, SQL Server, and SQLite.

---

## Mapped C# Functions

### **String Manipulation**
| C# Function    | MySQL               | SQL Server           | SQLite             |
|----------------|---------------------|----------------------|--------------------|
| `Trim`         | `TRIM(?)`          | `LTRIM(RTRIM(?))`    | `TRIM(?)`         |
| `TrimStart`    | `LTRIM(?)`         | `LTRIM(?)`           | `LTRIM(?)`        |
| `TrimEnd`      | `RTRIM(?)`         | `RTRIM(?)`           | `RTRIM(?)`        |
| `Substring`    | `SUBSTRING(?)`     | `SUBSTRING(?)`       | `SUBSTR(?)`       |
| `ToUpper`      | `UPPER(?)`         | `UPPER(?)`           | `UPPER(?)`        |
| `ToLower`      | `LOWER(?)`         | `LOWER(?)`           | `LOWER(?)`        |
| `Concat`       | `CONCAT(?)`        | `CONCAT(?)`          | `CONCAT(?)`       |

### **String Properties**
| C# Property    | MySQL               | SQL Server           | SQLite             |
|----------------|---------------------|----------------------|--------------------|
| `Length`       | `CHAR_LENGTH(?)`   | `LEN(?)`             | `LENGTH(?)`       |

---

#### Example Usage
```csharp
query.Where(x => x.Name.Trim() == "John");
query.GroupBy(x => x.Name.Trim());
query.OrderBy(x => x.Name.Trim());
```