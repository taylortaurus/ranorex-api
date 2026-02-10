# WebDocument.Navigate Method (String, Boolean)

> **Summary:** Instructs the web browser associated with this web document to navigate to the specified url.


| | WebDocumentNavigate Method (String, Boolean) |
|---|---|

 
> **Summary:** Instructs the web browser associated with this web document to navigate to the specified url .
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Navigate(
	string url,
	bool waitForLoaded
)Public Sub Navigate ( 
	url As String,
	waitForLoaded As Boolean
)
```

 
#### Parameters
 url Type: System String 
 The URL to navigate to. waitForLoaded Type: System Boolean 
 Specifies whether this method should block until the new document has been loaded. Remarks An infinite timeout is used when waiting for the document to be loaded. 
The url may be absolute ( http://www.host.com/path/to/webpage ) or relative ( path/to/webpage ) to the current URL of the web document.
 See Also 
#### Reference
 WebDocument Class Navigate Overload Ranorex Namespace