# Validate.AttributeNotContains Method (RepoItemInfo, String, String, String)

> **Summary:** Validates if the attribute of the element for the specified repository item does not contain the specific value.


| | ValidateAttributeNotContains Method (RepoItemInfo, String, String, String) |
|---|---|

 
> **Summary:** Validates if the attribute of the element for the specified repository item does not contain the specific value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AttributeNotContains(
	RepoItemInfo itemInfo,
	string name,
	string value,
	string message
)Public Shared Sub AttributeNotContains ( 
	itemInfo As RepoItemInfo,
	name As String,
	value As String,
	message As String
)
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. name Type: System String 
 The name of the attribute to validate. value Type: System String 
 The value of the attribute to contain. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object, " {1} " by the attribute name , " {2} " by the string representation of the actual attribute value (or " (not retrieved) " if the attribute could not be retrieved), and " {3} " by the string representation of the expected value . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If value is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class AttributeNotContains Overload Ranorex Namespace