# Host.OpenBrowser Method (String, String, Boolean)

> **Summary:** Opens a web page in the specified browser.


| | HostOpenBrowser Method (String, String, Boolean) |
|---|---|

 
> **Summary:** Opens a web page in the specified browser.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int OpenBrowser(
	string url,
	string browserName,
	bool killExisting
)Public Function OpenBrowser ( 
	url As String,
	browserName As String,
	killExisting As Boolean
) As Integer
```

 
#### Parameters
 url Type: System String 
 The URL of the web page to open. browserName Type: System String 
 The name of the browser to open. Can either be "firefox", "ie" or "chrome". killExisting Type: System Boolean 
 Specifies whether any running browser instances should be closed first. 
#### Return Value
 Type: Int32 
 The process ID of the browser. See Also 
#### Reference
 Host Class OpenBrowser Overload Ranorex Namespace