# ReportEnvironment.GetDependentFilesWithQualifiers Method

> **Summary:** Get a list of all files which belong to the report environment. This covers default ranorex resource files (e.g. View-File, XSL-Transformation file, png resources, all files referenced by the report data-file or explicit reference-file and all files contained in the custom report file directory (if defined).


| | ReportEnvironmentGetDependentFilesWithQualifiers Method |
|---|---|

 
> **Summary:** Get a list of all files which belong to the report environment. This covers default ranorex resource files (e.g. View-File, XSL-Transformation file, png resources, all files referenced by the report data-file or explicit reference-file and all files contained in the custom report file directory (if defined).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Dictionary<string, ReportEnvironmentReportFileQualifier> GetDependentFilesWithQualifiers()Public Function GetDependentFilesWithQualifiers As Dictionary(Of String, ReportEnvironmentReportFileQualifier)
```

 
#### Return Value
 Type: Dictionary String , ReportEnvironment ReportFileQualifier 
 Dictionary of filepath with ownership qualifiers See Also 
#### Reference
 ReportEnvironment Class Ranorex.Core.Reporting Namespace