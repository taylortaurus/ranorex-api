# ValueConverter.ToFriendlyString Method

> **Summary:** Creates a human readable string representation of an object.


| | ValueConverterToFriendlyString Method |
|---|---|

 
> **Summary:** Creates a human readable string representation of an object.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string ToFriendlyString(
	Object value
)Public Shared Function ToFriendlyString ( 
	value As Object
) As String
```

 
#### Parameters
 value Type: System Object 
 The object instance to convert to its human readable string representation. 
#### Return Value
 Type: String 
 The object converted to a human readable string. Remarks In contrast to ToString(Object, String) , no base64 encoding is used. Use this method for getting string representations of objects in UIs and RanoreXPaths. See Also 
#### Reference
 ValueConverter Class Ranorex.Core Namespace