# Host.ClearBrowserCookies Method (String, String)

> **Summary:** Deletes all cookies from specified browser. Warning: Stored passwords or other important information will be deleted.


| | HostClearBrowserCookies Method (String, String) |
|---|---|

 
> **Summary:** Deletes all cookies from specified browser. Warning: Stored passwords or other important information will be deleted.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void ClearBrowserCookies(
	string browserName,
	string userProfile
)Public Sub ClearBrowserCookies ( 
	browserName As String,
	userProfile As String
)
```

 
#### Parameters
 browserName Type: System String 
 The name of the browser where the cookies should be deleted. Can either be "firefox", "ie" or "chrome". userProfile Type: System String 
 User profile to delete cookies. Only supported for Firefox and Chrome. See Also 
#### Reference
 Host Class ClearBrowserCookies Overload Ranorex Namespace