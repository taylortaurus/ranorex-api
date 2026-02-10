# Validate.Exists Method (RepoItemInfo, String, Boolean)

> **Summary:** Validates if the element for the specified repository item exists.


| | ValidateExists Method (RepoItemInfo, String, Boolean) |
|---|---|

 
> **Summary:** Validates if the element for the specified repository item exists.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Exists(
	RepoItemInfo itemInfo,
	string message,
	bool exceptionOnFail
)Public Shared Function Exists ( 
	itemInfo As RepoItemInfo,
	message As String,
	exceptionOnFail As Boolean
) As Boolean
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object. exceptionOnFail Type: System Boolean 
 A value specifying if an exception should be thrown if the validation fails. 
#### Return Value
 Type: Boolean 
 True if the element for the repository item exists; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and exceptionOnFail is true . |

 See Also 
#### Reference
 Validate Class Exists Overload Ranorex Namespace