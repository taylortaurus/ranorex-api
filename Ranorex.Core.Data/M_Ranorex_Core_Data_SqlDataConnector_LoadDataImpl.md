# SqlDataConnector.LoadDataImpl Method

> **Summary:** Loads the data from the source using the provided ConnectionString and SQL Query.


| | SqlDataConnectorLoadDataImpl Method |
|---|---|

 
> **Summary:** Loads the data from the source using the provided [ConnectionString](P_Ranorex_Core_Data_SqlDataConnector_ConnectionString.md) and SQL [Query](P_Ranorex_Core_Data_SqlDataConnector_Query.md).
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
 The loaded columns. rows Type: Ranorex.Core.Data RowCollection 
 The loaded rows. Exceptions 
| Exception | Condition |
|---|---|
| [DataException](T_Ranorex_Core_Data_DataException.md) | If loading the data fails, e.g. if the connection to the database cannot be established. |

 See Also 
#### Reference
 SqlDataConnector Class Ranorex.Core.Data Namespace