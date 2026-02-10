# Element.GetAttributeValueText Method (String, Regex)

> **Summary:** Returns the value of an attribute converted to its string representation. If a regex is provided, only the part of the string representation matching the regular expression is returned.


| | ElementGetAttributeValueText Method (String, Regex) |
|---|---|

 
> **Summary:** Returns the value of an attribute converted to its string representation. If a regex is provided, only the part of the string representation matching the regular expression is returned.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string GetAttributeValueText(
	string name,
	Regex regex
)Public Function GetAttributeValueText ( 
	name As String,
	regex As Regex
) As String
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. regex Type: System.Text.RegularExpressions Regex 
 A regular expression that defines which part of the attribute value string representation should be returned. If more than a single group (= whole match) is captured by the regex, the second group (mark using "(?<1>expression)") is returned. 
#### Return Value
 Type: String 
 The value of the attribute converted to its string representation and optionally matched by the provided regex regular expression. 
#### Implements
 IElement GetAttributeValueText(String, Regex) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If name is null . |

 Remarks This method internally calls GetAttributeValue(String) and converts the returned value to its string representation using the ValueConverter . See Also 
#### Reference
 Element Class GetAttributeValueText Overload Ranorex.Core Namespace