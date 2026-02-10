# DataConnector.LoadData Method

> **Summary:** Loads the data from the source.


| | DataConnectorLoadData Method |
|---|---|

 
> **Summary:** Loads the data from the source.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void LoadData(
	out ColumnCollection columns,
	out RowCollection rows
)Public Sub LoadData ( 
	<OutAttribute> ByRef columns As ColumnCollection,
	<OutAttribute> ByRef rows As RowCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The loaded columns. rows Type: Ranorex.Core.Data RowCollection 
 The loaded rows. Remarks Calls LoadDataImpl(ColumnCollection , RowCollection ) to perform the actual operation. See Also 
#### Reference
 DataConnector Class Ranorex.Core.Data Namespace