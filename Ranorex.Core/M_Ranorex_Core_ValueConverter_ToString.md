# ValueConverter.ToString Method

> **Summary:** Creates a string representation of an object.


| | ValueConverterToString Method |
|---|---|

 
> **Summary:** Creates a string representation of an object.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string ToString(
	Object value
)Public Shared Function ToString ( 
	value As Object
) As String
```

 
#### Parameters
 value Type: System Object 
 The object instance to convert to its string representation. 
#### Return Value
 Type: String 
 The object as string. Remarks Use this method for storing and loading values (round trip). If the object cannot be converted using the ToFriendlyString(Object) method, it is serialized into a base64 string. See Also 
#### Reference
 ValueConverter Class Ranorex.Core Namespace