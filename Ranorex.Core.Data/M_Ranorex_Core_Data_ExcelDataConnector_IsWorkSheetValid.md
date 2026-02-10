# ExcelDataConnector.IsWorkSheetValid Method

> **Summary:** Determines whether the specified workSheetName is a valid work sheet in the specified workbookFilename.


| | ExcelDataConnectorIsWorkSheetValid Method |
|---|---|

 
> **Summary:** Determines whether the specified workSheetName is a valid work sheet in the specified workbookFilename .
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsWorkSheetValid(
	string workbookFilename,
	string workSheetName
)Public Shared Function IsWorkSheetValid ( 
	workbookFilename As String,
	workSheetName As String
) As Boolean
```

 
#### Parameters
 workbookFilename Type: System String 
 The file name of the workbook to inspect. workSheetName Type: System String 
 The work sheet to check. 
#### Return Value
 Type: Boolean 
 true if the specified workSheetName is a valid work sheet in the specified workbookFilename ; otherwise, false . See Also 
#### Reference
 ExcelDataConnector Class Ranorex.Core.Data Namespace