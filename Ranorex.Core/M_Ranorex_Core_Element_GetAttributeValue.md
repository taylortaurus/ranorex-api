# Element.GetAttributeValue Method

> **Summary:** Returns the value of an attribute.


| | ElementGetAttributeValue Method |
|---|---|

 
> **Summary:** Returns the value of an attribute.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object GetAttributeValue(
	string name
)Public Function GetAttributeValue ( 
	name As String
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. 
#### Return Value
 Type: Object 
 The value of the attribute. 
#### Implements
 IElement GetAttributeValue(String) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |

 See Also 
#### Reference
 Element Class Ranorex.Core Namespace