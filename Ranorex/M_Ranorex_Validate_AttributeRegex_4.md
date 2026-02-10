# Validate.AttributeRegex Method (RepoItemInfo, String, Regex)

> **Summary:** Validates if the attribute of the element for the specified repository item matches a specific regular expression.


| | ValidateAttributeRegex Method (RepoItemInfo, String, Regex) |
|---|---|

 
> **Summary:** Validates if the attribute of the element for the specified repository item matches a specific regular expression.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AttributeRegex(
	RepoItemInfo itemInfo,
	string name,
	Regex regex
)Public Shared Sub AttributeRegex ( 
	itemInfo As RepoItemInfo,
	name As String,
	regex As Regex
)
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. name Type: System String 
 The name of the attribute to validate. regex Type: System.Text.RegularExpressions Regex 
 The regular expression to validate the attribute value string representation against. Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class AttributeRegex Overload Ranorex Namespace