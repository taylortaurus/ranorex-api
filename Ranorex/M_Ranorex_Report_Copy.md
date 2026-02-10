# Report.Copy Method (ReportEnvironment, String)

> **Summary:** Copies a XML or zipped XML report file and all the external files referenced by the report file to a file. This method automatically handles copying from and to zipped and unzipped report files.


| | ReportCopy Method (ReportEnvironment, String) |
|---|---|

 
> **Summary:** Copies a XML or zipped XML report file and all the external files referenced by the report file to a file. This method automatically handles copying from and to zipped and unzipped report files.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Copy(
	ReportEnvironment reportEnvironment,
	string destinationReportFileName
)Public Shared Sub Copy ( 
	reportEnvironment As ReportEnvironment,
	destinationReportFileName As String
)
```

 
#### Parameters
 reportEnvironment Type: Ranorex.Core.Reporting ReportEnvironment 
 Current report environment. destinationReportFileName Type: System String 
 Full path to copy the report file to. Remarks Make sure the report is saved first to copy all files. Only currently existing files are copied. See Also 
#### Reference
 Report Class Copy Overload Ranorex Namespace