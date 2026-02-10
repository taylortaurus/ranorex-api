# IReportLogger.LogData Method

> **Summary:** Logs a data message.


| | IReportLoggerLogData Method |
|---|---|

 
> **Summary:** Logs a data message.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid LogData(
	ReportLevel level,
	string category,
	string message,
	Object data,
	IDictionary<string, string> metaInfos
)Sub LogData ( 
	level As ReportLevel,
	category As String,
	message As String,
	data As Object,
	metaInfos As IDictionary(Of String, String)
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The message level. category Type: System String 
 The category name. message Type: System String 
 An optional message string for the data. data Type: System Object 
 The message data object (can also be a null reference). metaInfos Type: System.Collections.Generic IDictionary String , String 
 Advanced reference information for use in the report. Remarks The Report class calls this method for each attached IReportLogger instance when the LogData(ReportLevel, String, Object) method is called. The logger should store the method arguments in the data store. 
You should handle all the data types you will pass to the [LogData(ReportLevel, String, Object)](../Ranorex/M_Ranorex_Report_LogData.md) method in that method. By default, Ranorex uses this method to store screenshot and snapshot data in a report, so make sure that you handle data of type [Bitmap](https://docs.microsoft.com/dotnet/api/system.drawing.bitmap) and [ElementSnapshot](T_Ranorex_Core_ElementSnapshot.md). Additionally, the [Report](../Ranorex/T_Ranorex_Report.md).[Link](../Ranorex/T_Ranorex_Link.md) method passes a [Uri](https://docs.microsoft.com/dotnet/api/system.uri) object to that method that can be used to add a link to the report.
 See Also 
#### Reference
 IReportLogger Interface Ranorex.Core Namespace