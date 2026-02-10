# Validate.AttributeEqual Method (RepoItemInfo, String, Object)

> **Summary:** Validates if the attribute of the element for the specified repository item matches a specific value.


| | ValidateAttributeEqual Method (RepoItemInfo, String, Object) |
|---|---|

 
> **Summary:** Validates if the attribute of the element for the specified repository item matches a specific value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void AttributeEqual(
	RepoItemInfo itemInfo,
	string name,
	Object value
)Public Shared Sub AttributeEqual ( 
	itemInfo As RepoItemInfo,
	name As String,
	value As Object
)
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. name Type: System String 
 The name of the attribute to validate. value Type: System Object 
 The value of the attribute to match. Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class AttributeEqual Overload Ranorex Namespace