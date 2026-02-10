# DataSources.Get Method

> **Summary:** Retrieves a DataCache representing a data connectors defined in the current TestSuite.


| | DataSourcesGet Method |
|---|---|

 
> **Summary:** Retrieves a [DataCache](../Ranorex.Core.Data/T_Ranorex_Core_Data_DataCache.md) representing a data connectors defined in the current TestSuite.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DataCache Get(
	string name
)Public Shared Function Get ( 
	name As String
) As DataCache
```

 
#### Parameters
 name Type: System String 
 The name of the data connectors to retrieve. 
#### Return Value
 Type: DataCache 
 A DataCache instance or null if no source with that name was found. See Also 
#### Reference
 DataSources Class Ranorex Namespace