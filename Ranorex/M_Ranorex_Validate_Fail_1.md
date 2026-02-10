# Validate.Fail Method (String)

> **Summary:** Always lets the validation fail.


| | ValidateFail Method (String) |
|---|---|

 
> **Summary:** Always lets the validation fail.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Fail(
	string message
)Public Shared Sub Fail ( 
	message As String
)
```

 
#### Parameters
 message Type: System String 
 The message to log. Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | Always thrown. |

 Remarks Use this method to mark a 'test case' or 'smart folder' as failed and immediately exit the current module and test iteration. See Also 
#### Reference
 Validate Class Fail Overload Ranorex Namespace