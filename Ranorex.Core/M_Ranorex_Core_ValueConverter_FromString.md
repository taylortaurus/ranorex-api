# ValueConverter.FromString Method (String, Type)

> **Summary:** Creates an instance of the specified type from string data.


| | ValueConverterFromString Method (String, Type) |
|---|---|

 
> **Summary:** Creates an instance of the specified type from string data.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Object FromString(
	string value,
	Type targetType
)Public Shared Function FromString ( 
	value As String,
	targetType As Type
) As Object
```

 
#### Parameters
 value Type: System String 
 The string data representation of the type. targetType Type: System Type 
 The target type to convert to. 
#### Return Value
 Type: Object 
 The object instance. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If value is null and targetType is a value type or targetType is null . |
| [Exception](https://docs.microsoft.com/dotnet/api/system.exception) | If the value cannot be converted to the specified targetType . |
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If the value cannot be parsed and converted to the specified targetType . |

 See Also 
#### Reference
 ValueConverter Class FromString Overload Ranorex.Core Namespace