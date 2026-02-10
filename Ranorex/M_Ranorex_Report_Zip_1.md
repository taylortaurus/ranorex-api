# Report.Zip Method (String, String, String)

> **Summary:** Zips the XML report file and all the external files referenced by the report file to a zip file with the extension ".rxzlog".


| | ReportZip Method (String, String, String) |
|---|---|

 
> **Summary:** Zips the XML report file and all the external files referenced by the report file to a zip file with the extension ".rxzlog".
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Zip(
	string sourceLog,
	string targetDirectory,
	string zipReportFileName
)Public Shared Sub Zip ( 
	sourceLog As String,
	targetDirectory As String,
	zipReportFileName As String
)
```

 
#### Parameters
 sourceLog Type: System String 
 Full path to the source report file. targetDirectory Type: System String 
 Directory to save zipped XML report file in. If null or empty, CurrentDirectory is used. zipReportFileName Type: System String 
 Name of the zipped report file. The ".rxzlog" extension is added by default. See Also 
#### Reference
 Report Class Zip Overload Ranorex Namespace