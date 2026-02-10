# IDataContext.ReloadData Method (Boolean)

> **Summary:** Reloads the data from the data Source associated with this context and optionally reloads data in ancestor contexts, too.


| | IDataContextReloadData Method (Boolean) |
|---|---|

 
> **Summary:** Reloads the data from the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) associated with this context and optionally reloads data in ancestor contexts, too.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid ReloadData(
	bool withAncestors
)Sub ReloadData ( 
	withAncestors As Boolean
)
```

 
#### Parameters
 withAncestors Type: System Boolean 
 A value specifying if the data in ancestor contexts should also be reloaded. See Also 
#### Reference
 IDataContext Interface ReloadData Overload Ranorex.Core.Data Namespace