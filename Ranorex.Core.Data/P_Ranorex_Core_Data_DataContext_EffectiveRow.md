# DataContext.EffectiveRow Property

> **Summary:** Gets the effective row the context is currently positioned at, that is the CurrentRow of this context concatenated with the current rows of all ancestor contexts.


| | DataContextEffectiveRow Property |
|---|---|

 
> **Summary:** Gets the effective row the context is currently positioned at, that is the [CurrentRow](P_Ranorex_Core_Data_DataContext_CurrentRow.md) of this context concatenated with the current rows of all ancestor contexts.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Row EffectiveRow { get; }Public ReadOnly Property EffectiveRow As Row
	Get
```

 
#### Property Value
 Type: Row 
 The current effective row. 
#### Implements
 IDataContext EffectiveRow 
 See Also 
#### Reference
 DataContext Class Ranorex.Core.Data Namespace