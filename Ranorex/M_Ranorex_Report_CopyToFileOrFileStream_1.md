# Report.CopyToFileOrFileStream Method (String, String, Stream)

> **Summary:** Copies a XML or zipped XML report file and all the external files referenced by the report file to a file or stream. This method automatically handles copying from and to zipped and unzipped report files.


| | ReportCopyToFileOrFileStream Method (String, String, Stream) |
|---|---|

 
**Note: This API is now obsolete.**
 
> **Summary:** Copies a XML or zipped XML report file and all the external files referenced by the report file to a file or stream. This method automatically handles copying from and to zipped and unzipped report files.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[ObsoleteAttribute("Use Report.Copy(string sourceLog, string destinationReportFileName)")]
public static void CopyToFileOrFileStream(
	string sourceLog,
	string destinationReportFileName,
	Stream fileStream
)<ObsoleteAttribute("Use Report.Copy(string sourceLog, string destinationReportFileName)")>
Public Shared Sub CopyToFileOrFileStream ( 
	sourceLog As String,
	destinationReportFileName As String,
	fileStream As Stream
)
```

 
#### Parameters
 sourceLog Type: System String 
 Full path to the source report file. destinationReportFileName Type: System String 
 Full path to copy the report file to. fileStream Type: System.IO Stream 
 The file stream to write to or null . Remarks Make sure the report is saved first to copy all files. Only currently existing files are copied. See Also 
#### Reference
 Report Class CopyToFileOrFileStream Overload Ranorex Namespace