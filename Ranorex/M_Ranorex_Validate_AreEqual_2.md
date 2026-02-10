# Validate.AreEqual Method (Object, Object, String, Validate.Options)

> **Summary:** Validates if the actual value of an object equals an expected value.


| | ValidateAreEqual Method (Object, Object, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the actual value of an object equals an expected value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool AreEqual(
	Object actual,
	Object expected,
	string message,
	ValidateOptions options
)Public Shared Function AreEqual ( 
	actual As Object,
	expected As Object,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 actual Type: System Object 
 The actual value of the object. expected Type: System Object 
 The expected value of the object. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of actual , " {1} " by the string representation of expected . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if actual and expected are equal; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class AreEqual Overload Ranorex Namespace