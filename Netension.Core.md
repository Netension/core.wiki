The package provides base classes and interfaces for useful structures without any technology dependency.

# Enumeration class
[Enumerations](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum) are a thin language wrapper around an integral type. You might want to limit their use to when you are storing one value from a closed set of values. Classification based on sizes (small, medium, large) is a good example. Using enums for control flow or more robust abstractions can be a code smell. This type of usage leads to fragile code with many control flow statements checking values of the enum.

Instead, you can create Enumeration classes that enable all the rich features of an object-oriented language.

## Usage
Firstly, define Enumeration class with necessary values.

```csharp
public class ExampleEnumeration : Enumeration
{
    public string Value { get; }

    public static ExampleEnumeration Example1 => new ExampleEnumeration(1, "Name1", "Value1");
    public static ExampleEnumeration Example2 => new ExampleEnumeration(2, "Name2", "Value2");

    public ExampleEnumeration(int id, string name, string value)
        : base(id, name)
    {
        Value = value;
    }
}
```

Use defined Enumeration class instances similar to constants.
```csharp
public void Method()
{
    Console.WriteLine($"Name: {ExampleEnumeration.Example1.Name}, Value: {ExampleEnumeration.Example1.Value}");
    Console.WriteLine($"Name: {ExampleEnumeration.Example2.Name}, Value: {ExampleEnumeration.Example2.Value}");
}
```

> [String interpolation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated) makes possible to use variables inside a [string](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.1). 
> For example:
> ```csharp
> Console.WriteLine($"Name {object.Name}");
> ```
> This equals with the following statement:
> ```csharp
> Console.WriteLine(string.Format("Name {0}", object.Name));
> ```