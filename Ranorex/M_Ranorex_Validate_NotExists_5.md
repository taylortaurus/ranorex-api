# Validate.NotExists Method (RepoItemInfo, String)

> **Summary:** Validates if the element for the specified repository item does not exist.


| | ValidateNotExists Method (RepoItemInfo, String) |
|---|---|

 
> **Summary:** Validates if the element for the specified repository item does not exist.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void NotExists(
	RepoItemInfo itemInfo,
	string message
)Public Shared Sub NotExists ( 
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
 Validate Class NotExists Overload Ranorex Namespace