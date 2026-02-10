# IDataContext.RemoveParameter Method

> **Summary:** Removes the parameter with the specified name from this context.


| | IDataContextRemoveParameter Method |
|---|---|

 
> **Summary:** Removes the parameter with the specified name from this context.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopybool RemoveParameter(
	string name
)Function RemoveParameter ( 
	name As String
) As Boolean
```

 
#### Parameters
 name Type: System String 
 The name of the parameter. 
#### Return Value
 Type: Boolean 
 true if the parameter was successfully removed from the context; otherwise, false . This method also returns false if the parameter is not found. See Also 
#### Reference
 IDataContext Interface Ranorex.Core.Data Namespace