# Report.Screenshot Method (String, Element, Boolean)

> **Summary:** Logs a message containing a screenshot of a specified element.


| | ReportScreenshot Method (String, Element, Boolean) |
|---|---|

 
> **Summary:** Logs a message containing a screenshot of a specified element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Screenshot(
	string message,
	Element target,
	bool highlightWithinSurroundingArea
)Public Shared Sub Screenshot ( 
	message As String,
	target As Element,
	highlightWithinSurroundingArea As Boolean
)
```

 
#### Parameters
 message Type: System String 
 An optional message for the screenshot. target Type: Ranorex.Core Element 
 The element to make the screenshot from. highlightWithinSurroundingArea Type: System Boolean 
 If set to true the screenshot will not only contain the element, but also its surrounding area and will highlight the element within it. Remarks Screenshots will not show up in the console logger. See Also 
#### Reference
 Report Class Screenshot Overload Ranorex Namespace