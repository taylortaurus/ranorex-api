# Host.OpenBrowser Method (String, String, String, Boolean, Boolean)

> **Summary:** Opens a web page in the specified browser.


| | HostOpenBrowser Method (String, String, String, Boolean, Boolean) |
|---|---|

 
> **Summary:** Opens a web page in the specified browser.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int OpenBrowser(
	string url,
	string browserName,
	string browserArgs,
	bool killExisting,
	bool maximized
)Public Function OpenBrowser ( 
	url As String,
	browserName As String,
	browserArgs As String,
	killExisting As Boolean,
	maximized As Boolean
) As Integer
```

 
#### Parameters
 url Type: System String 
 The URL of the web page to open. browserName Type: System String 
 The name of the browser to open. Can either be "firefox", "ie", "chrome", "chromium" or "edge". browserArgs Type: System String 
 Additional command line arguments to pass to the browser. killExisting Type: System Boolean 
 Specifies whether any running browser instances should be closed first. maximized Type: System Boolean 
 Specifies whether the started browser instances should be started maximized. 
#### Return Value
 Type: Int32 
 The process ID of the browser. See Also 
#### Reference
 Host Class OpenBrowser Overload Ranorex Namespace