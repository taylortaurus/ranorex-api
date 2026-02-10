# ReportEnvironment.CreateFromViewFilename Method

> **Summary:** Creates report environment from full View-File path and path to report template.


| | ReportEnvironmentCreateFromViewFilename Method |
|---|---|

 
> **Summary:** Creates report environment from full View-File path and path to report template.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ReportEnvironment CreateFromViewFilename(
	string viewFilePath,
	string customFilesDirectory
)Public Shared Function CreateFromViewFilename ( 
	viewFilePath As String,
	customFilesDirectory As String
) As ReportEnvironment
```

 
#### Parameters
 viewFilePath Type: System String 
 Full path to the report View-File (.rxlog extension) customFilesDirectory Type: System String 
 Path to report template. Use string.Empty if no template is used. 
#### Return Value
 Type: ReportEnvironment 
 New instance of report environment. See Also 
#### Reference
 ReportEnvironment Class Ranorex.Core.Reporting Namespace