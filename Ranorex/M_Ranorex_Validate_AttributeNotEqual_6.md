# Validate.AttributeNotEqual Method (RepoItemInfo, String, Object, String, Validate.Options)

> **Summary:** Validates if the attribute of the element for the specified repository item does not match a specific value.


| | ValidateAttributeNotEqual Method (RepoItemInfo, String, Object, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the attribute of the element for the specified repository item does not match a specific value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool AttributeNotEqual(
	RepoItemInfo itemInfo,
	string name,
	Object value,
	string message,
	ValidateOptions options
)Public Shared Function AttributeNotEqual ( 
	itemInfo As RepoItemInfo,
	name As String,
	value As Object,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. name Type: System String 
 The name of the attribute to validate. value Type: System Object 
 The value of the attribute not to match. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object, " {1} " by the attribute name , " {2} " by the string representation of the actual attribute value (or " (not retrieved) " if the attribute could not be retrieved), and " {3} " by the string representation of the expected value . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if the attribute value does not match the specified value ; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class AttributeNotEqual Overload Ranorex Namespace