# DataConnector.StoreDataImpl Method

> **Summary:** If implemented by an inheriting class, stores the data to the data source.


| | DataConnectorStoreDataImpl Method |
|---|---|

 
> **Summary:** If implemented by an inheriting class, stores the data to the data source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected abstract void StoreDataImpl(
	ColumnCollection columns,
	RowCollection rows
)Protected MustOverride Sub StoreDataImpl ( 
	columns As ColumnCollection,
	rows As RowCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The columns to store. rows Type: Ranorex.Core.Data RowCollection 
 The rows to store. Remarks If implemented by an inheriting class, this method anew stores all data to the data source. See Also 
#### Reference
 DataConnector Class Ranorex.Core.Data Namespace