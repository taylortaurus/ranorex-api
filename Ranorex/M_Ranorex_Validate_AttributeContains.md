# Validate.AttributeContains Method (IElement, String, String)

> **Summary:** Validates if the attribute of the specified element contains a specific value.


| | ValidateAttributeContains Method (IElement, String, String) |
|---|---|

 
> **Summary:** Validates if the attribute of the specified element contains a specific value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AttributeContains(
	IElement element,
	string name,
	string value
)Public Shared Sub AttributeContains ( 
	element As IElement,
	name As String,
	value As String
)
```

 
#### Parameters
 element Type: Ranorex.Core IElement 
 The element to validate. name Type: System String 
 The name of the attribute to validate. value Type: System String 
 The value of the attribute to contain. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If value is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class AttributeContains Overload Ranorex Namespace