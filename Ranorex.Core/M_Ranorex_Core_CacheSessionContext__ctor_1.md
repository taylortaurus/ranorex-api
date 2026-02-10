# CacheSessionContext Constructor (Boolean)

> **Summary:** Creates a new context for a CacheSession.


| | CacheSessionContext Constructor (Boolean) |
|---|---|

 
> **Summary:** Creates a new context for a CacheSession .
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic CacheSessionContext(
	bool forceNew
)Public Sub New ( 
	forceNew As Boolean
)
```

 
#### Parameters
 forceNew Type: System Boolean 
 If set to true , the creation of a new CacheSession is forced. Remarks All element operations from calling the constructor of a CacheSessionContext to calling the Dispose method are cached in a CacheSession . 
If forceNew is false , a new CacheSession is only constructed if there is no active CacheSession yet.
 See Also 
#### Reference
 CacheSessionContext Class CacheSessionContext Overload Ranorex.Core Namespace