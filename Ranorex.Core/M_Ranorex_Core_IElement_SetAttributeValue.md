# IElement.SetAttributeValue Method (String, Object)

> **Summary:** Sets the value of an attribute.


| | IElementSetAttributeValue Method (String, Object) |
|---|---|

 
> **Summary:** Sets the value of an attribute.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid SetAttributeValue(
	string name,
	Object value
)Sub SetAttributeValue ( 
	name As String,
	value As Object
)
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. value Type: System Object 
 The value to set. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |
| [SetAttributeFailedException](../Ranorex/T_Ranorex_SetAttributeFailedException.md) | Thrown if setting the attribute value failed. |

 See Also 
#### Reference
 IElement Interface SetAttributeValue Overload Ranorex.Core Namespace