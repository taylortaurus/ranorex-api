# ValueToStringDelegate Delegate

> **Summary:** A custom handler creating serialized strings from values.


| | ValueToStringDelegate Delegate |
|---|---|

 
> **Summary:** A custom handler creating serialized strings from values.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate string ValueToStringDelegate(
	Object value
)Public Delegate Function ValueToStringDelegate ( 
	value As Object
) As String
```

 
#### Parameters
 value Type: System Object 
 The object to convert. 
#### Return Value
 Type: String 
 The string representation of the object. Remarks For user-readable "friendly" strings use object.ToString() instead. See Also 
#### Reference
 Ranorex.Core Namespace