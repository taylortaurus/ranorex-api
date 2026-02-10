# ValueConverter.TryFromString(T) Method (String, Object)

> **Summary:** Creates an instance of the specified type from string data.


| | ValueConverterTryFromStringT Method (String, Object) |
|---|---|

 
> **Summary:** Creates an instance of the specified type from string data.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryFromString<T>(
	string value,
	out Object result
)
Public Shared Function TryFromString(Of T) ( 
	value As String,
	<OutAttribute> ByRef result As Object
) As Boolean
```

 
#### Parameters
 value Type: System String 
 The string data representation of the type. result Type: System Object 
 When this method returns, contains the converted object instance. 
#### Type Parameters
 T The target type. 
#### Return Value
 Type: Boolean 
 If true the value can be converted to the specified T . See Also 
#### Reference
 ValueConverter Class TryFromString Overload Ranorex.Core Namespace