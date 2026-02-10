# Validate.Options.TryParse Method

> **Summary:** Tries parsing the given String to a ValidateOptions instance.


| | ValidateOptionsTryParse Method |
|---|---|

 
> **Summary:** Tries parsing the given [String](https://docs.microsoft.com/dotnet/api/system.string) to a [Validate Options](T_Ranorex_Validate_Options.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryParse(
	string optionsString,
	out ValidateOptions options
)Public Shared Function TryParse ( 
	optionsString As String,
	<OutAttribute> ByRef options As ValidateOptions
) As Boolean
```

 
#### Parameters
 optionsString Type: System String 
 A string representing the validate options. options Type: Ranorex Validate Options 
 When this method returns, contains a Validate Options instance if parsing succeeded, null otherwise. 
#### Return Value
 Type: Boolean 
 True if parsing succeeded, otherwise false . See Also 
#### Reference
 Validate Options Class Ranorex Namespace