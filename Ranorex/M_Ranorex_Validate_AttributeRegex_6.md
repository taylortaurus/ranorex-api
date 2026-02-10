# Validate.AttributeRegex Method (RepoItemInfo, String, Regex, String, Validate.Options)

> **Summary:** Validates if the attribute of the element for the specified repository item matches a specific regular expression.


| | ValidateAttributeRegex Method (RepoItemInfo, String, Regex, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the attribute of the element for the specified repository item matches a specific regular expression.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool AttributeRegex(
	RepoItemInfo itemInfo,
	string name,
	Regex regex,
	string message,
	ValidateOptions options
)Public Shared Function AttributeRegex ( 
	itemInfo As RepoItemInfo,
	name As String,
	regex As Regex,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 itemInfo Type: Ranorex.Core.Repository RepoItemInfo 
 The RepoItemInfo object for the repository item. name Type: System String 
 The name of the attribute to validate. regex Type: System.Text.RegularExpressions Regex 
 The regular expression to validate the attribute value string representation against. message Type: System String 
 The message to log. " {0} " is replaced by the name of the itemInfo object, " {1} " by the attribute name , " {2} " by the string representation of the actual attribute value (or " (not retrieved) " if the attribute could not be retrieved), and " {3} " by the string representation of regex . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if the specified regex matches the attribute value; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class AttributeRegex Overload Ranorex Namespace