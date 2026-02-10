# ReportEnvironment.Create Method

> **Summary:** Creates report environment from filename, path and path to report template.


| | ReportEnvironmentCreate Method |
|---|---|

 
> **Summary:** Creates report environment from filename, path and path to report template.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ReportEnvironment Create(
	string reportViewName,
	string reportFileDirectory,
	string customFilesDirectory
)Public Shared Function Create ( 
	reportViewName As String,
	reportFileDirectory As String,
	customFilesDirectory As String
) As ReportEnvironment
```

 
#### Parameters
 reportViewName Type: System String 
 Name of the report View-File (.rxlog extension) reportFileDirectory Type: System String 
 Root directory containing the report. customFilesDirectory Type: System String 
 Path to report template. Use string.Empty if no template is used. 
#### Return Value
 Type: ReportEnvironment 
 New instance of report environment. See Also 
#### Reference
 ReportEnvironment Class Ranorex.Core.Reporting Namespace