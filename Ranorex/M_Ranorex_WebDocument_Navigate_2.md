# WebDocument.Navigate Method (String, Boolean, Duration)

> **Summary:** Instructs the web browser associated with this web document to navigate to the specified url.


| | WebDocumentNavigate Method (String, Boolean, Duration) |
|---|---|

 
> **Summary:** Instructs the web browser associated with this web document to navigate to the specified url .
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Navigate(
	string url,
	bool waitForLoaded,
	Duration timeout
)Public Sub Navigate ( 
	url As String,
	waitForLoaded As Boolean,
	timeout As Duration
)
```

 
#### Parameters
 url Type: System String 
 The URL to navigate to. waitForLoaded Type: System Boolean 
 Specifies whether this method should block until the new document has been loaded. timeout Type: Ranorex Duration 
 Specifies the maximum time to wait for the document to be loaded. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the timeout is negative. |
| [RanorexException](T_Ranorex_RanorexException.md) | If the specified timeout elapsed before the document is loaded. |

 Remarks The url may be absolute ( http://www.host.com/path/to/webpage ) or relative ( path/to/webpage ) to the current URL of the web document. See Also 
#### Reference
 WebDocument Class Navigate Overload Ranorex Namespace