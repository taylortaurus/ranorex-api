# IDataContext.Reset Method (Boolean)

> **Summary:** Resets the data context, i.e. sets the context to its initial position which is before the first data row, and optionally also its ancestors.


| | IDataContextReset Method (Boolean) |
|---|---|

 
> **Summary:** Resets the data context, i.e. sets the context to its initial position which is before the first data row, and optionally also its ancestors.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid Reset(
	bool withAncestors
)Sub Reset ( 
	withAncestors As Boolean
)
```

 
#### Parameters
 withAncestors Type: System Boolean 
 A value specifying if the ancestors of this context should also be reset. See Also 
#### Reference
 IDataContext Interface Reset Overload Ranorex.Core.Data Namespace