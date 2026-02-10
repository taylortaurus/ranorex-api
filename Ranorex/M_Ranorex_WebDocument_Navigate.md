# WebDocument.Navigate Method (String)

> **Summary:** Instructs the web browser associated with this web document to navigate to the specified url.


| | WebDocumentNavigate Method (String) |
|---|---|

 
> **Summary:** Instructs the web browser associated with this web document to navigate to the specified url .
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Navigate(
	string url
)Public Sub Navigate ( 
	url As String
)
```

 
#### Parameters
 url Type: System String 
 The URL to navigate to. Remarks An infinite timeout is used to wait for the document to be loaded. 
The url may be absolute ( http://www.host.com/path/to/webpage ) or relative ( path/to/webpage ) to the current URL of the web document.
 See Also 
#### Reference
 WebDocument Class Navigate Overload Ranorex Namespace