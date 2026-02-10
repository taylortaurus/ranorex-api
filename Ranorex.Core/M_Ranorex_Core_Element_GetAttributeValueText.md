# Element.GetAttributeValueText Method (String)

> **Summary:** Returns the value of an attribute converted to its string representation.


| | ElementGetAttributeValueText Method (String) |
|---|---|

 
> **Summary:** Returns the value of an attribute converted to its string representation.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string GetAttributeValueText(
	string name
)Public Function GetAttributeValueText ( 
	name As String
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. 
#### Return Value
 Type: String 
 The value of the attribute converted to its string representation. 
#### Implements
 IElement GetAttributeValueText(String) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |

 Remarks This method internally calls GetAttributeValue(String) and converts the returned value to its string representation using the ValueConverter . See Also 
#### Reference
 Element Class GetAttributeValueText Overload Ranorex.Core Namespace