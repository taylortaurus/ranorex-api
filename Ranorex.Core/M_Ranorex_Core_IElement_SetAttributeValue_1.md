# IElement.SetAttributeValue Method (String, String)

> **Summary:** Sets the value of an attribute.


| | IElementSetAttributeValue Method (String, String) |
|---|---|

 
> **Summary:** Sets the value of an attribute.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid SetAttributeValue(
	string name,
	string value
)Sub SetAttributeValue ( 
	name As String,
	value As String
)
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. value Type: System String 
 The value to set as string. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |
| [SetAttributeFailedException](../Ranorex/T_Ranorex_SetAttributeFailedException.md) | Thrown if setting the attribute value failed or the string value could not be converted to the attribute's type. |

 See Also 
#### Reference
 IElement Interface SetAttributeValue Overload Ranorex.Core Namespace