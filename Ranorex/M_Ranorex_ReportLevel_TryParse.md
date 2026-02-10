# ReportLevel.TryParse Method

> **Summary:** Tries parsing reportLevelString to a ReportLevel instance.


| | ReportLevelTryParse Method |
|---|---|

 
> **Summary:** Tries parsing reportLevelString to a [ReportLevel](T_Ranorex_ReportLevel.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryParse(
	string reportLevelString,
	out ReportLevel reportLevel
)Public Shared Function TryParse ( 
	reportLevelString As String,
	<OutAttribute> ByRef reportLevel As ReportLevel
) As Boolean
```

 
#### Parameters
 reportLevelString Type: System String 
 A string representing a report level. reportLevel Type: Ranorex ReportLevel 
 When this method returns, contains a ReportLevel instance if parsing succeeded, null otherwise. 
#### Return Value
 Type: Boolean 
 True if parsing succeeded, otherwise false . See Also 
#### Reference
 ReportLevel Structure Ranorex Namespace