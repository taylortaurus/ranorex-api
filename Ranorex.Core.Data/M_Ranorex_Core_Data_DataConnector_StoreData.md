# DataConnector.StoreData Method

> **Summary:** Stores the data to the data source.


| | DataConnectorStoreData Method |
|---|---|

 
> **Summary:** Stores the data to the data source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void StoreData(
	ColumnCollection columns,
	RowCollection rows
)Public Sub StoreData ( 
	columns As ColumnCollection,
	rows As RowCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The columns to store. rows Type: Ranorex.Core.Data RowCollection 
 The rows to store. Remarks Calls StoreDataImpl(ColumnCollection, RowCollection) to perform the actual operation. See Also 
#### Reference
 DataConnector Class Ranorex.Core.Data Namespace