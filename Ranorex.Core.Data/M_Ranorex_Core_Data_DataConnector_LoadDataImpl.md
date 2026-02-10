# DataConnector.LoadDataImpl Method

> **Summary:** If implemented by an inheriting class, loads the data from the source.


| | DataConnectorLoadDataImpl Method |
|---|---|

 
> **Summary:** If implemented by an inheriting class, loads the data from the source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected abstract void LoadDataImpl(
	out ColumnCollection columns,
	out RowCollection rows
)Protected MustOverride Sub LoadDataImpl ( 
	<OutAttribute> ByRef columns As ColumnCollection,
	<OutAttribute> ByRef rows As RowCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The loaded columns. rows Type: Ranorex.Core.Data RowCollection 
 The loaded rows. Remarks If implemented by an inheriting class, this method anew loads all data from the data source. See Also 
#### Reference
 DataConnector Class Ranorex.Core.Data Namespace