# ExcelDataConnector.LoadColumnsImpl Method (ColumnCollection, Int32)

> **Summary:** Loads the data columns and number of rows from the source.


| | ExcelDataConnectorLoadColumnsImpl Method (ColumnCollection, Int32) |
|---|---|

 
> **Summary:** Loads the data columns and number of rows from the source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected override void LoadColumnsImpl(
	out ColumnCollection columns,
	out int rowCount
)Protected Overrides Sub LoadColumnsImpl ( 
	<OutAttribute> ByRef columns As ColumnCollection,
	<OutAttribute> ByRef rowCount As Integer
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The loaded columns. rowCount Type: System Int32 
 The number of rows. Remarks This method tries to load the first row in the WorksheetRange , only, and calculates the number of rows by taking the range into account. See Also 
#### Reference
 ExcelDataConnector Class LoadColumnsImpl Overload Ranorex.Core.Data Namespace