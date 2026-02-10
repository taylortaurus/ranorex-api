# Validate.Attribute Method (Element, String, Regex, String)

> **Summary:** Validates if the attribute of the specified element matches a specific regular expression.


| | ValidateAttribute Method (Element, String, Regex, String) |
|---|---|

 
> **Summary:** Validates if the attribute of the specified element matches a specific regular expression.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Attribute(
	Element element,
	string name,
	Regex regex,
	string message
)Public Shared Sub Attribute ( 
	element As Element,
	name As String,
	regex As Regex,
	message As String
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to validate. name Type: System String 
 The name of the attribute to validate. regex Type: System.Text.RegularExpressions Regex 
 The regular expression to validate the attribute value string representation against. message Type: System String 
 The message to log. " {0} " is replaced by the string representation of the element , " {1} " by the attribute name , " {2} " by the string representation of the actual attribute value (or " (not retrieved) " if the attribute could not be retrieved), and " {3} " by the string representation of regex . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If regex is null . |
| [ValidationException](T_Ranorex_ValidationException.md) | If the validation fails. |

 See Also 
#### Reference
 Validate Class Attribute Overload Ranorex Namespace