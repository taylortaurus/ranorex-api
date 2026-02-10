# ValueConverter.TryFromString Method (String, Type, Object)

> **Summary:** Creates an instance of the specified type from string data.


| | ValueConverterTryFromString Method (String, Type, Object) |
|---|---|

 
> **Summary:** Creates an instance of the specified type from string data.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryFromString(
	string value,
	Type targetType,
	out Object result
)Public Shared Function TryFromString ( 
	value As String,
	targetType As Type,
	<OutAttribute> ByRef result As Object
) As Boolean
```

 
#### Parameters
 value Type: System String 
 The string data representation of the type. targetType Type: System Type 
 The target type to convert to. result Type: System Object 
 When this method returns, contains the converted object instance. 
#### Return Value
 Type: Boolean 
 If true the value can be converted to the specified targetType . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If value is null and targetType is a value type or targetType is null . |

 See Also 
#### Reference
 ValueConverter Class TryFromString Overload Ranorex.Core Namespace