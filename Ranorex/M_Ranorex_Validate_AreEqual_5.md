# Validate.AreEqual Method (String, Regex, String)

> **Summary:** Validates if the given regular expression matches the given string.


| | ValidateAreEqual Method (String, Regex, String) |
|---|---|

 
> **Summary:** Validates if the given regular expression matches the given string.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AreEqual(
	string actual,
	Regex regex,
	string message
)Public Shared Sub AreEqual ( 
	actual As String,
	regex As Regex,
	message As String
)
```

 
#### Parameters
 actual Type: System String 
 The string to match. regex Type: System.Text.RegularExpressions Regex 
 The regular expression to match. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of actual , " {1} " by the string representation of regex . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class AreEqual Overload Ranorex Namespace