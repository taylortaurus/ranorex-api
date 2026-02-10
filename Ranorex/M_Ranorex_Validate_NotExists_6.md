# Validate.NotExists Method (RepoItemInfo, String, Validate.Options)

> **Summary:** Validates if the element for the specified repository item does not exist.


| | ValidateNotExists Method (RepoItemInfo, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the element for the specified repository item does not exist.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool NotExists(
	RepoItemInfo itemInfo,
	string message,
	ValidateOptions options
)Public Shared Function NotExists ( 
	itemInfo As RepoItemInfo,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object. options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if the element for the repository item does not exist; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class NotExists Overload Ranorex Namespace