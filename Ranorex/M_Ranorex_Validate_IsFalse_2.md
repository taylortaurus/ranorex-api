# Validate.IsFalse Method (Boolean, String, Validate.Options)

> **Summary:** Validates if the given condition is false.


| | ValidateIsFalse Method (Boolean, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the given condition is false .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsFalse(
	bool condition,
	string message,
	ValidateOptions options
)Public Shared Function IsFalse ( 
	condition As Boolean,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 condition Type: System Boolean 
 The condition to validate. message Type: System String 
 The message to log. options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 true if the specified condition is false; otherwise, false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class IsFalse Overload Ranorex Namespace