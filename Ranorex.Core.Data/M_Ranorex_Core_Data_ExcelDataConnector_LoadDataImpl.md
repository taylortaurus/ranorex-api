# ExcelDataConnector.LoadDataImpl Method

> **Summary:** Loads the data from the source.


| | ExcelDataConnectorLoadDataImpl Method |
|---|---|

 
> **Summary:** Loads the data from the source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected override void LoadDataImpl(
	out ColumnCollection columns,
	out RowCollection rows
)Protected Overrides Sub LoadDataImpl ( 
	<OutAttribute> ByRef columns As ColumnCollection,
	<OutAttribute> ByRef rows As RowCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The loaded columns. rows Type: Ranorex.Core.Data RowCollection 
 The loaded rows. See Also 
#### Reference
 ExcelDataConnector Class Ranorex.Core.Data Namespace