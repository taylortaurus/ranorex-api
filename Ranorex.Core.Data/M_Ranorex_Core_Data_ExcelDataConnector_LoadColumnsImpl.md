# ExcelDataConnector.LoadColumnsImpl Method (ColumnCollection)

> **Summary:** Loads the data columns from the source.


| | ExcelDataConnectorLoadColumnsImpl Method (ColumnCollection) |
|---|---|

 
> **Summary:** Loads the data columns from the source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected override void LoadColumnsImpl(
	out ColumnCollection columns
)Protected Overrides Sub LoadColumnsImpl ( 
	<OutAttribute> ByRef columns As ColumnCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The loaded columns. Remarks This method tries to load the first row in the WorksheetRange , only. See Also 
#### Reference
 ExcelDataConnector Class LoadColumnsImpl Overload Ranorex.Core.Data Namespace