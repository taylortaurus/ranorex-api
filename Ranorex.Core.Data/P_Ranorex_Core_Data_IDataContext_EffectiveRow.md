# IDataContext.EffectiveRow Property

> **Summary:** Gets the effective row the context is currently positioned at, that is the CurrentRow of this context concatenated with the current rows of all ancestor contexts.


| | IDataContextEffectiveRow Property |
|---|---|

 
> **Summary:** Gets the effective row the context is currently positioned at, that is the [CurrentRow](P_Ranorex_Core_Data_IDataContext_CurrentRow.md) of this context concatenated with the current rows of all ancestor contexts.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyRow EffectiveRow { get; }ReadOnly Property EffectiveRow As Row
	Get
```

 
#### Property Value
 Type: Row 
 The current effective row. See Also 
#### Reference
 IDataContext Interface Ranorex.Core.Data Namespace