# Validate.AttributeRegex Method (IElement, String, Regex, String, Validate.Options)

> **Summary:** Validates if the attribute of the specified element matches a specific regular expression.


| | ValidateAttributeRegex Method (IElement, String, Regex, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the attribute of the specified element matches a specific regular expression.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool AttributeRegex(
	IElement element,
	string name,
	Regex regex,
	string message,
	ValidateOptions options
)Public Shared Function AttributeRegex ( 
	element As IElement,
	name As String,
	regex As Regex,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core IElement 
 The element to validate. name Type: System String 
 The name of the attribute to validate. regex Type: System.Text.RegularExpressions Regex 
 The regular expression to validate the attribute value string representation against. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the element , " {1} " by the attribute name , " {2} " by the string representation of the actual attribute value (or " (not retrieved) " if the attribute could not be retrieved), and " {3} " by the string representation of regex . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if the specified regex matches the attribute value; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If regex is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class AttributeRegex Overload Ranorex Namespace