# Validate.AreEqual Method (String, Regex, String, Validate.Options)

> **Summary:** Validates if the given regular expression matches the given string.


| | ValidateAreEqual Method (String, Regex, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the given regular expression matches the given string.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool AreEqual(
	string actual,
	Regex regex,
	string message,
	ValidateOptions options
)Public Shared Function AreEqual ( 
	actual As String,
	regex As Regex,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 actual Type: System String 
 The string to match. regex Type: System.Text.RegularExpressions Regex 
 The regular expression to match. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of actual , " {1} " by the string representation of regex . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if regex matches actual ; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If regex is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class AreEqual Overload Ranorex Namespace