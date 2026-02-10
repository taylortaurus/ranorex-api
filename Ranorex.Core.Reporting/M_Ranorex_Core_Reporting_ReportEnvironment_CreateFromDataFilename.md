# ReportEnvironment.CreateFromDataFilename Method

> **Summary:** Creates report environment from full Data-File path and path to report template.


| | ReportEnvironmentCreateFromDataFilename Method |
|---|---|

 
> **Summary:** Creates report environment from full Data-File path and path to report template.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ReportEnvironment CreateFromDataFilename(
	string dataFilePath,
	string customFilesDirectory
)Public Shared Function CreateFromDataFilename ( 
	dataFilePath As String,
	customFilesDirectory As String
) As ReportEnvironment
```

 
#### Parameters
 dataFilePath Type: System String 
 Full path to the report Data-File (.data extension) customFilesDirectory Type: System String 
 Path to report template. Use string.Empty if no template is used. 
#### Return Value
 Type: ReportEnvironment 
 New instance of report environment. See Also 
#### Reference
 ReportEnvironment Class Ranorex.Core.Reporting Namespace