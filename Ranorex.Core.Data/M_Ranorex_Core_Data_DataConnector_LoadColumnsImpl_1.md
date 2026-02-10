# DataConnector.LoadColumnsImpl Method (ColumnCollection, Int32)

> **Summary:** If implemented by an inheriting class, loads the data columns from the source and the number of rows in the data source.


| | DataConnectorLoadColumnsImpl Method (ColumnCollection, Int32) |
|---|---|

 
> **Summary:** If implemented by an inheriting class, loads the data columns from the source and the number of rows in the data source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected virtual void LoadColumnsImpl(
	out ColumnCollection columns,
	out int rowCount
)Protected Overridable Sub LoadColumnsImpl ( 
	<OutAttribute> ByRef columns As ColumnCollection,
	<OutAttribute> ByRef rowCount As Integer
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The loaded columns. rowCount Type: System Int32 
 The number of rows. Remarks The default implementation of this method calls LoadDataImpl(ColumnCollection , RowCollection ) and just returns the loaded columns and number of loaded rows. Inheriting classes should override this method if the can provide a more efficient way to just load the data columns. See Also 
#### Reference
 DataConnector Class LoadColumnsImpl Overload Ranorex.Core.Data Namespace