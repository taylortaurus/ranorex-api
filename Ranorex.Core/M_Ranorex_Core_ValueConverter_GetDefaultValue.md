# ValueConverter.GetDefaultValue Method

> **Summary:** Creates a default instance of the specified type.


| | ValueConverterGetDefaultValue Method |
|---|---|

 
> **Summary:** Creates a default instance of the specified type.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Object GetDefaultValue(
	Type targetType
)Public Shared Function GetDefaultValue ( 
	targetType As Type
) As Object
```

 
#### Parameters
 targetType Type: System Type 
 The target type to create a default instance of. 
#### Return Value
 Type: Object 
 The default instance or value for the targetType . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If the targetType is null . |

 See Also 
#### Reference
 ValueConverter Class Ranorex.Core Namespace