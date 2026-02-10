# Report.GetDependentFiles Method

> **Summary:** Gets all the external files referenced by the report file.


| | ReportGetDependentFiles Method |
|---|---|

 
**Note: This API is now obsolete.**
 
> **Summary:** Gets all the external files referenced by the report file.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[ObsoleteAttribute("Use TestReport.ReportEnvironment.GetDependentFiles()")]
public static IList<string> GetDependentFiles(
	string xmlReportFileName
)<ObsoleteAttribute("Use TestReport.ReportEnvironment.GetDependentFiles()")>
Public Shared Function GetDependentFiles ( 
	xmlReportFileName As String
) As IList(Of String)
```

 
#### Parameters
 xmlReportFileName Type: System String 
 Name of the XML report file. 
#### Return Value
 Type: IList String 
 A list of external relative filenames referenced by the report file. See Also 
#### Reference
 Report Class Ranorex Namespace