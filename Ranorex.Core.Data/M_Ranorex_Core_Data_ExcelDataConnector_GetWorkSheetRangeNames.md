# ExcelDataConnector.GetWorkSheetRangeNames Method

> **Summary:** Gets a list of valid ranges from the specified the work sheet.


| | ExcelDataConnectorGetWorkSheetRangeNames Method |
|---|---|

 
> **Summary:** Gets a list of valid ranges from the specified the work sheet.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IList<string> GetWorkSheetRangeNames(
	string workbookFilename,
	string workSheetName,
	bool searchForEffective
)Public Shared Function GetWorkSheetRangeNames ( 
	workbookFilename As String,
	workSheetName As String,
	searchForEffective As Boolean
) As IList(Of String)
```

 
#### Parameters
 workbookFilename Type: System String 
 The file name of the workbook to inspect. workSheetName Type: System String 
 The work sheet to inspect. searchForEffective Type: System Boolean 
 If set to true adds effective ranges to the list. 
#### Return Value
 Type: IList String 
 A list of valid ranges from the specified the work sheet. See Also 
#### Reference
 ExcelDataConnector Class Ranorex.Core.Data Namespace