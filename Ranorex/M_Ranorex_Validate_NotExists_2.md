# Validate.NotExists Method (Element, String, Validate.Options)

> **Summary:** Validates if the specified element does not exist.


| | ValidateNotExists Method (Element, String, ValidateOptions) |
|---|---|

 
> **Summary:** Validates if the specified element does not exist.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool NotExists(
	Element element,
	string message,
	ValidateOptions options
)Public Shared Function NotExists ( 
	element As Element,
	message As String,
	options As ValidateOptions
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to validate. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the element . options Type: Ranorex Validate Options 
 Additional Validate Options for this validation action. 
#### Return Value
 Type: Boolean 
 True if the element does not exist; otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails and options .[ExceptionOnFail](P_Ranorex_Validate_Options_ExceptionOnFail.md) is true . |

 See Also 
#### Reference
 Validate Class NotExists Overload Ranorex Namespace