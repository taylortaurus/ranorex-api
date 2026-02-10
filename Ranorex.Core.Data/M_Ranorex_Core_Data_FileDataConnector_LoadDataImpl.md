# FileDataConnector.LoadDataImpl Method

> **Summary:** Sets up a file watcher on the data file and creates instances for the columns and rows arguments.


| | FileDataConnectorLoadDataImpl Method |
|---|---|

 
> **Summary:** Sets up a file watcher on the data file and creates instances for the columns and rows arguments.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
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
 When this method returns, contains a new ColumnCollection instance. rows Type: Ranorex.Core.Data RowCollection 
 When this method returns, contains a new RowCollection instance that is bound to columns . See Also 
#### Reference
 FileDataConnector Class Ranorex.Core.Data Namespace