# CacheSessionContext.TryGetValue Method

> **Summary:** Tries to get the value for the specified key from the cache.


| | CacheSessionContextTryGetValue Method |
|---|---|

 
> **Summary:** Tries to get the value for the specified key from the cache.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryGetValue(
	Object key,
	out Object value
)Public Shared Function TryGetValue ( 
	key As Object,
	<OutAttribute> ByRef value As Object
) As Boolean
```

 
#### Parameters
 key Type: System Object 
 The key. value Type: System Object 
 When this method returns, contains the cached value for the specified key or null if the cache does not contain the specified key or the cache session is not active. 
#### Return Value
 Type: Boolean 
 true if the cache contained the specified key; otherwise false . See Also 
#### Reference
 CacheSessionContext Class Ranorex.Core Namespace