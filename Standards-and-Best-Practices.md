# Variables
Public variables should use Pascal case (`VariableName`) where local variables should use camel case (`variableName`).

`var` should be avoided in favour of solid data types to avoid confusion.

## Enums
Enums should:
- be named singular (INCORRECT `EStates`)
- be prefixed with `E` 
- begin with default value
- use the `[JsonConverter(typeof(JsonStringEnumConverter))]` attribute
- only use 0 as a non-value
- use CAPITILISED value names

### Example
```
[JsonConverter(typeof(JsonStringEnumConverter))]
public enum EState {
   UNKNOWN = 0,
   OK = 1,
   ERROR = 2,
   ...
}
```

## Strings
When handling strings use `StringBuilder` to join and edit strings. Doing this help prevent memory leaks.

When creating string prefixes such as `@` can be used to include variables.

### Example
```
StringBuilder builder = new StringBuilder();
builder.Append("The car make is ");
builder.Append(car.Make);
builder.ToString();
```

`@"The car make is {car.Make}"`

# Interfaces
Interfaces should be prefixed with `I` to distinguishing them from classes and be in a file with the same name.

### Example
```
public interface ICar {
   string Make { get; set; }
   string Model { get; set; }
   EFuel FuelType { get; set; }
   ...
}
```

# Classes
Classes should always inherit a interface or class.

### Example
```
public class Car : ICar {
   public string Make { get; set; }
   public string Model { get; set; }
   public EFuel FuelType { get; set; }
   ...
}
```

# Functions
Function should:
- use Pascal case naming
- prefix parameter names with `p`
- returning a `IReturnCode` with the type
- contain a `IReturnCode` variable to be returned
- contain try catch blocks to 

### Example
```
public JB.Common.IReturnCode<bool> FunctionName(bool pPropertyName) {
   JB.Common.IReturnCode<bool> rc = new JB.Common.ReturnCode<bool>();
   bool boolVariable = false;

   try {
      if (rc.Success) {
         boolVariable = pPropertyName;
      }
   }
   catch (Exception ex) {
      rc.ErrorCode = ErrorCodes.FUNCTION_NAME_FAILED;
      rc.Errors.Add(new JB.Common.Error(rc.ErrorCode, ex));
   }

   if (rc.Success) {
      rc.Data = boolVariable;
   }

   return rc;
}
```