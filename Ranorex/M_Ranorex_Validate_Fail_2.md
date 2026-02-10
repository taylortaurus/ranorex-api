# Validate.Fail Method (String, Validate.Options)

> **Summary:** Always lets the validation fail.


| | ValidateFail Method (String, ValidateOptions) |
|---|---|

 
> **Summary:** Always lets the validation fail.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Fail(
	string message,
	ValidateOptions options
)Public Shared Function Fail ( 
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 message Type: System String 
 The message to log. options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 Always returns false (unless a ValidationException is thrown depending on the passed options ). Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class Fail Overload Ranorex Namespace