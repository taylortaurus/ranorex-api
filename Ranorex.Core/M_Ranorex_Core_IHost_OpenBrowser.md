# IHost.OpenBrowser Method (String, String)

> **Summary:** Opens a web page in the specified browser.


| | IHostOpenBrowser Method (String, String) |
|---|---|

 
> **Summary:** Opens a web page in the specified browser.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyint OpenBrowser(
	string url,
	string browserName
)Function OpenBrowser ( 
	url As String,
	browserName As String
) As Integer
```

 
#### Parameters
 url Type: System String 
 The URL of the web page to open. browserName Type: System String 
 The name of the browser to open. Can either be "firefox", "ie", "chrome", "chromium" or "edge". 
#### Return Value
 Type: Int32 
 The process ID of the browser. See Also 
#### Reference
 IHost Interface OpenBrowser Overload Ranorex.Core Namespace