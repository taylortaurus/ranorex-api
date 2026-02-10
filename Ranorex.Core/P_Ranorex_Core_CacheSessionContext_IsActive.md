# CacheSessionContext.IsActive Property

> **Summary:** Gets a value indicating whether the current cache session is active.


| | CacheSessionContextIsActive Property |
|---|---|

 
> **Summary:** Gets a value indicating whether the current cache session is active.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsActive { get; }Public Shared ReadOnly Property IsActive As Boolean
	Get
```

 
#### Property Value
 Type: Boolean 
 true if the current cache session is active; otherwise, false . Remarks Currently, only the default cache session is not active; i.e. this property only returns false if you currently not within a cache session context. See Also 
#### Reference
 CacheSessionContext Class Ranorex.Core Namespace