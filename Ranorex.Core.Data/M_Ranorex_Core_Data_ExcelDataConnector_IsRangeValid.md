# ExcelDataConnector.IsRangeValid Method

> **Summary:** Determines whether the specified range is a valid range in the specified workSheetName in the work book workbookFilename.


| | ExcelDataConnectorIsRangeValid Method |
|---|---|

 
> **Summary:** Determines whether the specified range is a valid range in the specified workSheetName in the work book workbookFilename .
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsRangeValid(
	string workbookFilename,
	string workSheetName,
	string range
)Public Shared Function IsRangeValid ( 
	workbookFilename As String,
	workSheetName As String,
	range As String
) As Boolean
```

 
#### Parameters
 workbookFilename Type: System String 
 The file name of the workbook to inspect. workSheetName Type: System String 
 The work sheet to inspect. range Type: System String 
 The range to check. 
#### Return Value
 Type: Boolean 
 true if the specified range is a valid range in the specified workSheetName in the work book workbookFilename ; otherwise, false . See Also 
#### Reference
 ExcelDataConnector Class Ranorex.Core.Data Namespace