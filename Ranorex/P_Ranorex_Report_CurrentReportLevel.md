# Report.CurrentReportLevel Property

> **Summary:** Gets or sets the current report level that is the minimum ReportLevel message need to have to be included in the report.


| | ReportCurrentReportLevel Property |
|---|---|

 
**Note: This API is now obsolete.**
 
> **Summary:** Gets or sets the current report level that is the minimum [ReportLevel](T_Ranorex_ReportLevel.md) message need to have to be included in the report.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[ObsoleteAttribute("This property has been deprecated, use MinimumReportLevel instead.", 
	true)]
public static ReportLevel CurrentReportLevel { get; set; }<ObsoleteAttribute("This property has been deprecated, use MinimumReportLevel instead.", 
	true)>
Public Shared Property CurrentReportLevel As ReportLevel
	Get
	Set
```

 
#### Property Value
 Type: ReportLevel 
 The minimum report level that log entries need to have to be included in the report. Remarks The default level is Info . See Also 
#### Reference
 Report Class Ranorex Namespace