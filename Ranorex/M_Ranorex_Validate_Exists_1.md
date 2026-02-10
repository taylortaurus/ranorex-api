# Validate.Exists Method (Element, String)

> **Summary:** Validates if the specified element exists.


| | ValidateExists Method (Element, String) |
|---|---|

 
> **Summary:** Validates if the specified element exists.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Exists(
	Element element,
	string message
)Public Shared Sub Exists ( 
	element As Element,
	message As String
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to validate. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the element . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class Exists Overload Ranorex Namespace