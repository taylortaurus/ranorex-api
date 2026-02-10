# Validate.NotExists Method (RxPath, Duration, String, Validate.Options)

> **Summary:** Validates if the element for the specified path does not exist.


| | ValidateNotExists Method (RxPath, Duration, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the element for the specified path does not exist.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool NotExists(
	RxPath path,
	Duration searchTimeout,
	string message,
	ValidateOptions options
)Public Shared Function NotExists ( 
	path As RxPath,
	searchTimeout As Duration,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The path to validate. searchTimeout Type: Ranorex Duration 
 The time to keep looking for an element matching the path. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the path . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if the element for the path does not exist; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class NotExists Overload Ranorex Namespace