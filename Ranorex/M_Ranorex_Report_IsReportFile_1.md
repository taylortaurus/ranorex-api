# Report.IsReportFile Method (String, String)

> **Summary:** Determines if a file is a valid Ranorex report file.


| | ReportIsReportFile Method (String, String) |
|---|---|

 
> **Summary:** Determines if a file is a valid Ranorex report file.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsReportFile(
	string reportFileName,
	string fileFilter
)Public Shared Function IsReportFile ( 
	reportFileName As String,
	fileFilter As String
) As Boolean
```

 
#### Parameters
 reportFileName Type: System String 
 The file name to check. fileFilter Type: System String 
 A list of known file extensions that are not report files. 
#### Return Value
 Type: Boolean 
 True if the file is a valid Ranorex report file. See Also 
#### Reference
 Report Class IsReportFile Overload Ranorex Namespace