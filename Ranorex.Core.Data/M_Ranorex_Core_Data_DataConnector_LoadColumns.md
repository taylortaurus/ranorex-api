# DataConnector.LoadColumns Method

> **Summary:** Loads the data columns from the source.


| | DataConnectorLoadColumns Method |
|---|---|

 
> **Summary:** Loads the data columns from the source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void LoadColumns(
	out ColumnCollection columns
)Public Sub LoadColumns ( 
	<OutAttribute> ByRef columns As ColumnCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 When this method returns, contains the loaded columns. If loading the columns fails, the data source will return the last loaded columns. Remarks Calls LoadColumnsImpl(ColumnCollection ) to perform the actual operation. 
The default implementation of this method calls [LoadData(ColumnCollection , RowCollection )](M_Ranorex_Core_Data_DataConnector_LoadData.md) and just returns the loaded columns. Inheriting classes should override this method if the can provide a more efficient way to just load the data columns.
 See Also 
#### Reference
 DataConnector Class Ranorex.Core.Data Namespace