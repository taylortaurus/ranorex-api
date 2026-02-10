# Report.Unzip Method

> **Summary:** Unzips a zipped XML report file (with the extension ".rxzlog") and all the external files references.


| | ReportUnzip Method |
|---|---|

 
> **Summary:** Unzips a zipped XML report file (with the extension ".rxzlog") and all the external files references.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string Unzip(
	string zipReportFileName,
	string targetDirectory
)Public Shared Function Unzip ( 
	zipReportFileName As String,
	targetDirectory As String
) As String
```

 
#### Parameters
 zipReportFileName Type: System String 
 Full file path of the zipped ".rxzlog" file. targetDirectory Type: System String 
 The directory to save extracted XML report file in. 
#### Return Value
 Type: String 
 The full file path of the extracted XML report file. See Also 
#### Reference
 Report Class Ranorex Namespace