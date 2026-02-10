# Report.Zip Method (ReportEnvironment, String, String)

> **Summary:** Zips the XML report file and all the external files referenced by the report file to a zip file with the extension ".rxzlog".


| | ReportZip Method (ReportEnvironment, String, String) |
|---|---|

 
> **Summary:** Zips the XML report file and all the external files referenced by the report file to a zip file with the extension ".rxzlog".
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Zip(
	ReportEnvironment reportEnvironment,
	string targetDirectory,
	string zipReportFileName
)Public Shared Sub Zip ( 
	reportEnvironment As ReportEnvironment,
	targetDirectory As String,
	zipReportFileName As String
)
```

 
#### Parameters
 reportEnvironment Type: Ranorex.Core.Reporting ReportEnvironment 
 Active report environment. targetDirectory Type: System String 
 Directory to save zipped XML report file in. If null or empty, CurrentDirectory is used. zipReportFileName Type: System String 
 Name of the zipped report file. The ".rxzlog" extension is added by default. See Also 
#### Reference
 Report Class Zip Overload Ranorex Namespace