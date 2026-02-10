# Validate.Exists Method (String, Duration, String)

> **Summary:** Validates if the element for the specified path exists.


| | ValidateExists Method (String, Duration, String) |
|---|---|

 
> **Summary:** Validates if the element for the specified path exists.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Exists(
	string path,
	Duration searchTimeout,
	string message
)Public Shared Sub Exists ( 
	path As String,
	searchTimeout As Duration,
	message As String
)
```

 
#### Parameters
 path Type: System String 
 The path to validate. searchTimeout Type: Ranorex Duration 
 The time to keep looking for an element matching the path. message Type: System String 
 The message to log. " {0} " is replaced by the path . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class Exists Overload Ranorex Namespace