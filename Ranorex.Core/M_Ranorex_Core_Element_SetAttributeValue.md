# Element.SetAttributeValue Method (String, Object)

> **Summary:** Sets the value of an attribute.


| | ElementSetAttributeValue Method (String, Object) |
|---|---|

 
> **Summary:** Sets the value of an attribute.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void SetAttributeValue(
	string name,
	Object value
)Public Sub SetAttributeValue ( 
	name As String,
	value As Object
)
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. value Type: System Object 
 The value to set. 
#### Implements
 IElement SetAttributeValue(String, Object) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |
| [SetAttributeFailedException](../Ranorex/T_Ranorex_SetAttributeFailedException.md) | Thrown if setting the attribute value failed. |

 See Also 
#### Reference
 Element Class SetAttributeValue Overload Ranorex.Core Namespace