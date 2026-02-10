# Duration.TryParse Method

> **Summary:** Tries parsing the given String to a Duration instance.


| | DurationTryParse Method |
|---|---|

 
> **Summary:** Tries parsing the given [String](https://docs.microsoft.com/dotnet/api/system.string) to a [Duration](T_Ranorex_Duration.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryParse(
	string durationString,
	out Duration duration
)Public Shared Function TryParse ( 
	durationString As String,
	<OutAttribute> ByRef duration As Duration
) As Boolean
```

 
#### Parameters
 durationString Type: System String 
 A string representing a duration. duration Type: Ranorex Duration 
 When this method returns, contains a Duration instance if parsing succeeded, null otherwise. 
#### Return Value
 Type: Boolean 
 True if parsing succeeded, otherwise false . See Also 
#### Reference
 Duration Class Ranorex Namespace