# IDataContext.Next Method (Boolean)

> **Summary:** Advances the context to the next data row.


| | IDataContextNext Method (Boolean) |
|---|---|

 
> **Summary:** Advances the context to the next data row.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopybool Next(
	bool withAncestors
)Function Next ( 
	withAncestors As Boolean
) As Boolean
```

 
#### Parameters
 withAncestors Type: System Boolean 
 If set to true , ancestors of this context are also advanced to the next row if this context passed its last local row. 
#### Return Value
 Type: Boolean 
 true if the context was successfully advances to the next row; false if the last row has been passed. See Also 
#### Reference
 IDataContext Interface Next Overload Ranorex.Core.Data Namespace