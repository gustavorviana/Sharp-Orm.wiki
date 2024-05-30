Column information validation is performed before inserting or updating a row using `Query<T>`.

## Using `System.ComponentModel.DataAnnotations.ValidationAttribute`

The validation is performed using the `System.ComponentModel.DataAnnotations.ValidationAttribute` class and its subclasses, such as `System.ComponentModel.DataAnnotations.RequiredAttribute`.

### Validation Examples

#### Required Field Validation

To validate that a field is required, use the `RequiredAttribute`:

```csharp
using System.ComponentModel.DataAnnotations;

public class ExampleModel
{
    [Required(ErrorMessage = "The Name field is required.")]
    public string Name { get; set; }

    public int Age { get; set; }
}
