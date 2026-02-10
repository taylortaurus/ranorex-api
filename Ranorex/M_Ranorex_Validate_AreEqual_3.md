# Validate.AreEqual Method (Object, Object, String, Boolean)

> **Summary:** Validates if the actual value of an object equals an expected value.


| | ValidateAreEqual Method (Object, Object, String, Boolean) |
|---|---|

 
> **Summary:** Validates if the actual value of an object equals an expected value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool AreEqual(
	Object actual,
	Object expected,
	string message,
	bool exceptionOnFail
)Public Shared Function AreEqual ( 
	actual As Object,
	expected As Object,
	message As String,
	exceptionOnFail As Boolean
) As Boolean
```

 
#### Parameters
 actual Type: System Object 
 The actual value of the object. expected Type: System Object 
 The expected value of the object. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of actual , " {1} " by the string representation of expected . exceptionOnFail Type: System Boolean 
 A value specifying if an exception should be thrown if the validation fails. 
#### Return Value
 Type: Boolean 
 True if actual and expected are equal; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and exceptionOnFail is true . |

 See Also 
#### Reference
 Validate Class AreEqual Overload Ranorex Namespace