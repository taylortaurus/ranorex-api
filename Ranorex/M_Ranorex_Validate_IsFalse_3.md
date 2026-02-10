# Validate.IsFalse Method (Boolean, String, Boolean)

> **Summary:** Validates if the given condition is false.


| | ValidateIsFalse Method (Boolean, String, Boolean) |
|---|---|

 
> **Summary:** Validates if the given condition is false .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsFalse(
	bool condition,
	string message,
	bool exceptionOnFail
)Public Shared Function IsFalse ( 
	condition As Boolean,
	message As String,
	exceptionOnFail As Boolean
) As Boolean
```

 
#### Parameters
 condition Type: System Boolean 
 The condition to validate. message Type: System String 
 The message to log. exceptionOnFail Type: System Boolean 
 A value specifying if an exception should be thrown if the validation fails. 
#### Return Value
 Type: Boolean 
 true if the specified condition is false; otherwise, false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and exceptionOnFail is true . |

 See Also 
#### Reference
 Validate Class IsFalse Overload Ranorex Namespace