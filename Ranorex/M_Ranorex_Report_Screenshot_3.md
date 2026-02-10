# Report.Screenshot Method (ReportLevel, String, String, Element, Boolean, IReportMetadata[])

> **Summary:** Logs a message containing a screenshot of a specified element.


| | ReportScreenshot Method (ReportLevel, String, String, Element, Boolean, IReportMetadata) |
|---|---|

 
> **Summary:** Logs a message containing a screenshot of a specified element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Screenshot(
	ReportLevel level,
	string category,
	string message,
	Element target,
	bool highlightWithinSurroundingArea,
	params IReportMetadata[] metaData
)Public Shared Sub Screenshot ( 
	level As ReportLevel,
	category As String,
	message As String,
	target As Element,
	highlightWithinSurroundingArea As Boolean,
	ParamArray metaData As IReportMetadata()
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The reporting level of the message. category Type: System String 
 The category name. message Type: System String 
 An optional message for the screenshot. target Type: Ranorex.Core Element 
 The element to make the screenshot from. highlightWithinSurroundingArea Type: System Boolean 
 If set to true the screenshot will not only contain the element, but also its surrounding area and will highlight the element within it. metaData Type: Ranorex.Core IReportMetadata 
 Advanced reference information for use in the report. Used by Ranorex internally. Remarks Screenshots will not show up in the console logger. See Also 
#### Reference
 Report Class Screenshot Overload Ranorex Namespace