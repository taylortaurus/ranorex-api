# ValueConverter.FromString(T) Method (String)

> **Summary:** Creates an instance of the specified type from string data.


| | ValueConverterFromStringT Method (String) |
|---|---|

 
> **Summary:** Creates an instance of the specified type from string data.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static T FromString<T>(
	string value
)
Public Shared Function FromString(Of T) ( 
	value As String
) As T
```

 
#### Parameters
 value Type: System String 
 The string data representation of the type. 
#### Type Parameters
 T The target type. 
#### Return Value
 Type: T 
 The object instance. Exceptions 
| Exception | Condition |
|---|---|
| [Exception](https://docs.microsoft.com/dotnet/api/system.exception) | If the value cannot be converted to the specified T . |

 See Also 
#### Reference
 ValueConverter Class FromString Overload Ranorex.Core Namespace