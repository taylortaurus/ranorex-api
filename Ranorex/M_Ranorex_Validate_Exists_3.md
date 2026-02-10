# Validate.Exists Method (Element, String, Boolean)

> **Summary:** Validates if the specified element exists.


| | ValidateExists Method (Element, String, Boolean) |
|---|---|

 
> **Summary:** Validates if the specified element exists.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Exists(
	Element element,
	string message,
	bool exceptionOnFail
)Public Shared Function Exists ( 
	element As Element,
	message As String,
	exceptionOnFail As Boolean
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to validate. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the element . exceptionOnFail Type: System Boolean 
 A value specifying if an exception should be thrown if the validation fails. 
#### Return Value
 Type: Boolean 
 True if the element exists; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and exceptionOnFail is true . |

 See Also 
#### Reference
 Validate Class Exists Overload Ranorex Namespace