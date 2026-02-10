# Validate.AttributeEqual Method (IElement, String, Object)

> **Summary:** Validates if the attribute of the specified element matches a specific value.


| | ValidateAttributeEqual Method (IElement, String, Object) |
|---|---|

 
> **Summary:** Validates if the attribute of the specified element matches a specific value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AttributeEqual(
	IElement element,
	string name,
	Object value
)Public Shared Sub AttributeEqual ( 
	element As IElement,
	name As String,
	value As Object
)
```

 
#### Parameters
 element Type: Ranorex.Core IElement 
 The element to validate. name Type: System String 
 The name of the attribute to validate. value Type: System Object 
 The value of the attribute to match. Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class AttributeEqual Overload Ranorex Namespace