# SqlDataConnector.StoreDataImpl Method

> **Summary:** Stores the data to the data source. Currently not supported.


| | SqlDataConnectorStoreDataImpl Method |
|---|---|

 
> **Summary:** Stores the data to the data source. Currently not supported.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected override void StoreDataImpl(
	ColumnCollection columns,
	RowCollection rows
)Protected Overrides Sub StoreDataImpl ( 
	columns As ColumnCollection,
	rows As RowCollection
)
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The columns to store. rows Type: Ranorex.Core.Data RowCollection 
 The rows to store. Exceptions 
| Exception | Condition |
|---|---|
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | Storing data to SQL databases is currently not supported. |

 Remarks This functionality is currently not supported by this data source. See Also 
#### Reference
 SqlDataConnector Class Ranorex.Core.Data Namespace