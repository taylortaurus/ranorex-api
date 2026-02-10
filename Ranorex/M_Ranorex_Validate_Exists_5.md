# Validate.Exists Method (RepoItemInfo, String)

> **Summary:** Validates if the element for the specified repository item exists.


| | ValidateExists Method (RepoItemInfo, String) |
|---|---|

 
> **Summary:** Validates if the element for the specified repository item exists.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Exists(
	RepoItemInfo itemInfo,
	string message
)Public Shared Sub Exists ( 
	itemInfo As RepoItemInfo,
	message As String
)
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object. Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class Exists Overload Ranorex Namespace