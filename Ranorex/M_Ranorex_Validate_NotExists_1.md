# Validate.NotExists Method (Element, String)

> **Summary:** Validates if the specified element does not exist.


| | ValidateNotExists Method (Element, String) |
|---|---|

 
> **Summary:** Validates if the specified element does not exist.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void NotExists(
	Element element,
	string message
)Public Shared Sub NotExists ( 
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
 Validate Class NotExists Overload Ranorex Namespace