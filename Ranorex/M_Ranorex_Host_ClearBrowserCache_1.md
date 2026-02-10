# Host.ClearBrowserCache Method (String, String)

> **Summary:** Clears the cache of the specified browser.


| | HostClearBrowserCache Method (String, String) |
|---|---|

 
> **Summary:** Clears the cache of the specified browser.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void ClearBrowserCache(
	string browserName,
	string userProfile
)Public Sub ClearBrowserCache ( 
	browserName As String,
	userProfile As String
)
```

 
#### Parameters
 browserName Type: System String 
 The name of the browser where the cache should be cleared. Can either be "firefox", "ie" or "chrome". userProfile Type: System String 
 User profile to clear cache. Only supported for Firefox and Chrome. See Also 
#### Reference
 Host Class ClearBrowserCache Overload Ranorex Namespace